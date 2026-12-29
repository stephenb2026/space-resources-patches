# space-resources-patches

Patch delivery host for the Space Resources game. The game checks
`patch-manifest.json` on launch and offers newer patches in-game.

Publishing a patch: commit `patches/<name>.pck.b64` (base64 of the
patch pack), then commit an updated `patch-manifest.json` with the
new patch_version, patch_url, decoded patch_size and patch_sha256.
Only compiled patch packs and the manifest live here — no source.
