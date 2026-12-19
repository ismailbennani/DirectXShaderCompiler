# DirectXShaderCompiler for Autofus

This fork builds `dxcompiler.dll` for the Windows program of the Autofus game
client, which uses it to compile its shaders for DirectX 12.

- The branch `autofus` is a release of Microsoft's DirectXShaderCompiler with
  Microsoft's own workflows removed and `.github/workflows/autofus-dxcompiler.yml`
  added.
- A new upstream release is brought in by a pull request into `autofus`, which
  is reviewed before it merges.
- Pushing a tag `autofus-<upstream version>` on the reviewed commit builds the
  DLL and publishes it in the release of that tag, with its SHA-256 and the
  licence of the source.
