
# ArchLinux: paquete no válido o dañado (firma PGP).

Ejecutar lo siguiente:
```Shell
$ sudo pacman -Syy
$ sudo pacman-key --refresh-keys
$ sudo pacman-key --populate archlinux
$ sudo pacman -Scc
$ sudo pacman -Syyu
$ sudo pacman -S archlinux-keyring
```
