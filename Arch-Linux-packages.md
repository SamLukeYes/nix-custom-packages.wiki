# pacman

**Warning:** `pacman` and other Arch-related programs here are mostly packaged for experimental purposes. Using `pacman` or its wrappers to install packages on a non-Arch-like distribution will break your system. You have been warned!

Currently, `pacman` and `arch-install-scripts` are available in nixpkgs. If [pacman-6.0.1](https://github.com/NixOS/nixpkgs/pull/188038) and [arch-install-scripts-26](https://github.com/NixOS/nixpkgs/pull/189678) have not yet reached your channel, please apply the following overlays before using Arch-related packages from this NUR repo:

```nix
final: prev: with prev;
{
  # https://github.com/NixOS/nixpkgs/pull/189678
  arch-install-scripts = callPackage "${
    builtins.fetchTarball "https://github.com/SamLukeYes/nixpkgs/archive/arch-install-scripts.tar.gz"
  }/pkgs/tools/misc/arch-install-scripts" {};

  # https://github.com/NixOS/nixpkgs/pull/188038
  pacman = callPackage "${
    builtins.fetchTarball "https://github.com/SamLukeYes/nixpkgs/archive/pacman.tar.gz"
  }/pkgs/tools/package-management/pacman" {};
}
```

To let `pacman` and its dependents work, you'll probably need to set up its configuration files in `/etc`. On NixOS, this can be done declaratively in `configuration.nix`.

Example:

```nix
{
  environment = {
    etc = {
      "makepkg.conf".source = "${pkgs.nur.repos.yes.archlinux.devtools}/share/devtools/makepkg-x86_64.conf";
      "pacman.conf".source = "${pkgs.nur.repos.yes.archlinux.devtools}/share/devtools/pacman-extra.conf";
      "pacman.d/gnupg".source = "${pkgs.nur.repos.yes.archlinux.pacman-gnupg}/etc/pacman.d/gnupg";
      "pacman.d/mirrorlist".text = ''
        Server = https://mirrors.bfsu.edu.cn/archlinux/$repo/os/$arch
        Server = https://m.mirrorz.org/archlinux/$repo/os/$arch
        Server = https://mirror.sjtu.edu.cn/archlinux/$repo/os/$arch
      '';
    };
  };
}
```

# devtools
### Testing status
*Please add your testing results here.*
| Script                | Work on NixOS?    | Work on Arch Linux? | Other distros (append here) |
| ---------             | ---------         | ---------           | ---------                   |
| archbuild             | yes               | untested            | ...                         |
| archco                | untested          | untested            | ...                         |
| archrelease           | untested          | untested            | ...                         |
| arch-nspawn           | yes               | untested            | ...                         |
| checkpkg              | untested          | untested            | ...                         |
| commitpkg             | untested          | untested            | ...                         |
| crossrepomove         | untested          | untested            | ...                         |
| diffpkg               | untested          | untested            | ...                         |
| export-pkgbuild-keys  | untested          | untested            | ...                         |
| finddeps              | untested          | untested            | ...                         |
| find-libdeps          | untested          | untested            | ...                         |
| lddd                  | untested          | untested            | ...                         |
| makechrootpkg         | yes               | untested            | ...                         |
| makerepropkg          | untested          | untested            | ...                         |
| mkarchroot            | yes               | untested            | ...                         |
| offload-build         | untested          | untested            | ...                         |
| rebuildpkgs           | untested          | untested            | ...                         |
| sogrep                | untested          | untested            | ...                         |