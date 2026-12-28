# FBX Diff Viewer: development

[← Back to the README](../README.md)

## Build

Requirements: a local Rider (its bundled JBR provides `javac`) and Node.js 18+. No Gradle.

```powershell
./build.ps1                                   # web bundle + Java + zip
./build.ps1 -SkipWeb                          # reuse the committed viewer.html
./build.ps1 -RiderHome "D:\Apps\Rider"        # non-default Rider location
./build.ps1 -RepositoryUrl https://host/path  # also write updatePlugins.xml
```

Output: `build/distributions/FbxDiff-<version>.zip`, plus `updatePlugins.xml` with `-RepositoryUrl`. The script prints the zip's SHA-256.

The Java code compiles against the Rider installation's `lib/*` and `plugins/jcef-plugin/lib/modules/*` jars, so it always matches the IDE it is built with.

## Release

1. Bump `<version>` in `src/main/resources/META-INF/plugin.xml` and add a `<change-notes>` entry.
2. Add a `## <version> — <date>` section to `CHANGELOG.md`.
3. If the viewer changed, run `./build.ps1` so `viewer.html` is regenerated.
4. Install `build/distributions/FbxDiff-<version>.zip` from disk once and check a real FBX diff.
5. Commit, then run `./release.ps1` (add `-Draft` to review the release on GitHub before publishing).

`release.ps1` stops on a dirty working tree, an existing tag or a missing CHANGELOG section. It builds with the committed `viewer.html`, pushes `HEAD`, and creates the GitHub release `v<version>` with the zip and an `updatePlugins.xml` that points at it. Users on the plugin repository URL get the update without changing anything.

## Layout

| Path | Contents |
|---|---|
| `src/main/java/com/byteplugins/fbxdiff/` | File type, diff tool, binary-tool substitutor, file editor, JCEF panel |
| `src/main/resources/META-INF/plugin.xml` | Descriptor; depends on the JCEF modules `intellij.libraries.jcef` and `intellij.platform.ui.jcef` |
| `src/main/resources/META-INF/THIRD_PARTY_NOTICES.txt` | Licenses of the bundled three.js and fflate; update it when upgrading three.js |
| `src/main/resources/fbxdiff/viewer.html` | Generated single-file viewer with three.js inlined. Do not edit; run the web build |
| `web/src/` | Viewer source (`viewer.js` and the `viewer.html` template), bundled by `web/build.mjs` (esbuild) |
| `web/test/` | Browser test harness (below) |

## How it plugs in

- `FbxFileType` registers `*.fbx` as a binary type, so diff contents arrive as binary `FileContent`s instead of an unknown type.
- `FbxDiffTool` (`com.intellij.diff.DiffTool`) accepts two-sided requests whose sides are FBX files or empty (added or deleted file).
- `FbxDiffToolSubstitutor` (`com.intellij.diff.impl.DiffToolSubstitutor`) replaces the built-in binary viewer with `FbxDiffTool` for FBX requests, so a saved diff-tool order cannot hide it.
- `FbxFileEditorProvider` opens `.fbx` files in the single-file viewer.
- `FbxViewerPanel` loads `viewer.html` into a `JBCefBrowser` and streams the file bytes as base64 chunks through the page API `FbxDiff.init / begin / chunk / end / empty / error`.

## Testing the viewer without the IDE

Put two FBX files into `testdata/` (git-ignored), for example with Git Bash:

```bash
git -C <repo> show <rev>:<path/to/model.fbx> > testdata/old.fbx
```

Then run `node web/test/serve.mjs` and open `http://127.0.0.1:47911/`. Query options: `?a=old.fbx&b=new.fbx`, `?a=none` (added file), `?mode=single&b=x.fbx`, `?dark=0`. The harness feeds the files through the same page API the plugin uses.

## Known limits

- Textures are not loaded (they sit next to the FBX, not inside it), so *Original* shading shows material colors only.
- "Vertices (≈Unity)" merges identical position + normal + UV + color tuples from the loader's triangle list. It approximates Unity's imported count; import settings such as weld vertices or normal recalculation can change Unity's number.
- A three-way merge of an FBX is not handled; the IDE's normal merge dialog is used.
- The build does not run the JetBrains Plugin Verifier. To run it by hand:
  `java -jar verifier-cli-<ver>-all.jar check-plugin build/distributions/FbxDiff-<ver>.zip "<Rider home>"`
  ([verifier-cli releases](https://github.com/JetBrains/intellij-plugin-verifier/releases)).


Bundled third-party licenses: [`THIRD_PARTY_NOTICES.txt`](../src/main/resources/META-INF/THIRD_PARTY_NOTICES.txt).
