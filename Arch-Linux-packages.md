# pacman

**Warning: Using `pacman` or its wrappers to install packages on a non-Arch-like distribution will break your system. You have been warned!**

To let `pacman` and its dependents work, you'll probably need to set up its configuration files in `/etc`. On NixOS, this can be done declaratively in `configuration.nix`.

Example:

```nix
{
  environment = {
    etc = {
      "makepkg.conf".source = "${pkgs.nur.repos.yes.archlinux.devtools}/share/devtools/makepkg-x86_64.conf";
      "pacman.conf".source = "${pkgs.nur.repos.yes.archlinux.devtools}/share/devtools/pacman-extra.conf";
      "pacman.d/mirrorlist".text = ''
        Server = https://mirrors.bfsu.edu.cn/archlinux/$repo/os/$arch
        Server = https://m.mirrorz.org/archlinux/$repo/os/$arch
        Server = https://mirror.sjtu.edu.cn/archlinux/$repo/os/$arch
      '';
    };
  };
  systemd = {
    services = {
      pacman-init = {
        script = ''
          export KEYRING_IMPORT_DIR=${pkgs.nur.repos.yes.archlinux.archlinux-keyring}/share/pacman/keyrings
          ${pkgs.pacman}/bin/pacman-key --init
          ${pkgs.pacman}/bin/pacman-key --populate archlinux
        '';
        serviceConfig = {
          RemainAfterExit = true;
          Type = "oneshot";
        };
        wantedBy = [ "multi-user.target" ];
      };
    };
  };
}
```

# devtools
**NOTE: `devtools` is currently broken with bash 5.2 in the latest nixpkgs unstable branches. Please manually override the bash used by `devtools` to build it.**
### Testing status
*Please add your testing results here.*
| Script                | NixOS | Arch Linux | Other distros (append here) |
| ---------             | ----- | ---------  | ---------                   |
| archbuild             | y     | u          | ...                         |
| archco                | u     | u          | ...                         |
| archrelease           | u     | u          | ...                         |
| arch-nspawn           | y     | u          | ...                         |
| checkpkg              | y     | u          | ...                         |
| commitpkg             | u     | u          | ...                         |
| crossrepomove         | u     | u          | ...                         |
| diffpkg               | u     | u          | ...                         |
| export-pkgbuild-keys  | u     | u          | ...                         |
| finddeps              | u     | u          | ...                         |
| find-libdeps          | u     | u          | ...                         |
| lddd                  | u     | u          | ...                         |
| makechrootpkg         | y     | u          | ...                         |
| makerepropkg          | u     | u          | ...                         |
| mkarchroot            | y     | u          | ...                         |
| offload-build         | u     | u          | ...                         |
| rebuildpkgs           | u     | u          | ...                         |
| sogrep                | u     | u          | ...                         |

y: basically work

p: partially work (please open an issue to describe the details)

n: not work at all (open an issue if it is unexpected)

u: entirely untested