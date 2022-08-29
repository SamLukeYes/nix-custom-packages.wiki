# Setup

To make devtools work, you need to set up pacman configuration files in `/etc`. On NixOS, this can be done declaratively in `configuration.nix`.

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

# Testing status
| Script                | Working?  |
| ---------             | --------- |
| archbuild             | yes       |
| archco                | untested  |
| archrelease           | untested  |
| arch-nspawn           | yes       |
| checkpkg              | untested  |
| commitpkg             | untested  |
| crossrepomove         | untested  |
| diffpkg               | untested  |
| export-pkgbuild-keys  | untested  |
| finddeps              | untested  |
| find-libdeps          | untested  |
| lddd                  | untested  |
| makechrootpkg         | yes       |
| makerepropkg          | untested  |
| mkarchroot            | yes       |
| offload-build         | untested  |
| rebuildpkgs           | untested  |
| sogrep                | untested  |