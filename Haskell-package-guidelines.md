# Haskell package guidelines

## Packaging policy

For Haskell packages we follow a very simplistic policy:

- package only executables (statically linked)
- library packages are generally avoided to greatest extent but an exception can be made

Packages are only considered for packaging when:

- on-device `cabal install` is tedious or not possible
- package is popular enough to have in repo

## Building

The build system **automatically detects** Cabal projects by the presence of `*.cabal` or `cabal.project` files in the source directory.
For simple packages, no custom build steps are needed. The build system handles everything.

> [!NOTE]
> All executables listed in `dist-newstyle/cache/plan.json` are installed by `termux_step_make_install`.
> To override this either write your own `termux_step_make_install` or build only the desired executable using:
> `cabal --config="$TERMUX_CABAL_CONFIG" build exe:<desired_executable_name>`

### Variables

- `TERMUX_GHC_OPTIMISATION`: optimisation level passed to `cabal configure`. Defaults to `-O` for release and `-O0` when `TERMUX_DEBUG_BUILD` is `true`.
- `TERMUX_CABAL_CONFIG`: path to custom cabal configuration (`cabal.config`) suitable for cross-compilation Use as `cabal --config="$TERMUX_CABAL_CONFIG" ...` if invoking manually (mainly necessary for `configure` and `build` commands).
- `TERMUX_PKG_EXTRA_CONFIGURE_ARGS`: passed directly to `cabal configure`. Use this to set cabal flags, constraints, etc. For example:

  ```
  TERMUX_PKG_EXTRA_CONFIGURE_ARGS="-f+lua -c pandoc+embed_data_files --allow-newer=base"
  ```

### Setup functions

These are called automatically during configure, but can also be called manually:

- `termux_setup_ghc`: sets up a GHC cross-compiler toolchain from [termux/ghc-cross-tools](https://github.com/termux/ghc-cross-tools). For on-device builds, it just verifies that the `ghc` package is installed.
- `termux_setup_cabal`: sets up `cabal` binary and generates a `cabal.config` configured for cross-compilation. For on-device builds, it just verifies that `cabal-install` package is installed.
- `termux_setup_ghc_iserv`: sets up `iserv` (GHC's external interpreter) for template haskell compilation during cross-compilation on CI. See [Template Haskell](#template-haskell) below.

## Template Haskell

Template Haskell is supported during cross-compilation via GHC's external interpreter (`iserv`) running under `proot` with `qemu-user` (for `arm` and `aarch64`).

`termux_setup_ghc_iserv` creates wrapper scripts (`termux-ghc-iserv`, `termux-ghc-iserv-dyn`) that execute the target-architecture `iserv` binary via `termux-proot-run`, allowing the host GHC to evaluate Template Haskell splices for the target platform.

To enable Template Haskell in a package, add the following in `termux_step_post_configure`:

```bash
termux_step_post_configure() {
 if [[ "$TERMUX_ON_DEVICE_BUILD" == false ]]; then # We do not need iserv for on device builds.
  termux_setup_ghc_iserv
  cat <<-EOF >>cabal.project.local
   package *
       ghc-options: -fexternal-interpreter -pgmi=$(command -v termux-ghc-iserv)
  EOF
 fi
}
```

> **Note**: `aosp-libs` must be in `TERMUX_PKG_BUILD_DEPENDS` for `proot` (and indirectly this) to work.

## Common patterns

### Patching broken dependencies

Some Hackage packages require patches for Android/Termux compatibility (e.g., `splitmix`, `entropy`, `cborg`, `basement`, etc). The current standard pattern is:

```bash
termux_step_post_configure() {
 # 1. Fetch the dependency source:
 cabal get splitmix-0.1.3.2 && mv splitmix{-*,}

 # 2. Apply patches:
 for f in "$TERMUX_PKG_BUILDER_DIR"/splitmix-patches/*.patch; do
  patch --silent -p1 -d splitmix <"$f"
 done

 # 3. Register as a local package for building:
 echo "packages: splitmix" >>cabal.project.local
}
```

### Changing `Custom` to `Simple` build-type

Dependencies using `build-type: Custom` in their `.cabal` file cannot be cross-compiled (Custom Setup requires running Haskell code on the host to configure the package). The workaround is to patch them to `Simple`:

```bash
sed -i -E 's|(build-type:\s*)Custom|\1Simple|' some-package/some-package.cabal
```

and then write their custom configuration/build using bash. For example, see [git-annex](https://github.com/termux/termux-packages/tree/22a68249785372d643b996df34cb0ab4e9952b13/packages/git-annex).

### Common runtime dependencies

All Haskell packages need these runtime dependencies:

- libffi
- libiconv
- libgmp
- libandroid-utimes

Some which uses `semaphore` requires:

- libandroid-posix-semaphore

## Notes

- On-device builds use the system-installed `ghc` and do not need `iserv`.
- If a package uses Template Haskell (even transitively through dependencies), you must set up `iserv` as described above.
