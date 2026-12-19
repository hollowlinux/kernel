# kollow kernel src

hollow's kernel is upstream **6.18.62** (stable tree, git.kernel.org) plus the patches in `patches/`.
`template` is the void `xbps-src` template that builds it (`srcpkgs/linux6.18-hollow`), `files/` holds the kernel config and build helpers.

- `patches/hollow-tree.patch`: hollow tree changes (includes the `security/prism` lsm)
- `patches/000*.patch`: x86 ia32 runtime gate, module requester env, lsm count
- `patches/fix-*.patch`, `fixdep-largefile.patch`: musl/ccache build fixes
- `files/x86_64-dotconfig-custom`: the shipped kernel `.config`

build: drop this folder into a void-packages checkout as `srcpkgs/linux6.18-hollow`, then provide your own
module signing key at `files/hollow-signing.pem` (the real key is private and not published), and run `./xbps-src pkg linux6.18-hollow`.
