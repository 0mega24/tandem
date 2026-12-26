# Install tandem

The program is called `tdm`. It runs on Linux and macOS and needs `git`.

## Nix

```sh
nix run github:0mega24/tandem -- version   # try it
nix profile install github:0mega24/tandem  # install it
```

## Packages

The [releases page](https://github.com/0mega24/tandem/releases) has .deb, .rpm and pacman
packages, and tarballs for Linux and macOS (amd64 and arm64). The packages include shell
completions. Download the file and `checksums.txt`, then check and install:

```sh
sha256sum --check --ignore-missing checksums.txt
sudo apt install ./tandem_*_amd64.deb              # Debian, Ubuntu
sudo dnf install ./tandem-*.x86_64.rpm             # Fedora, RHEL
sudo pacman -U ./tandem-*-x86_64.pkg.tar.zst       # Arch, Artix
```

## Go

```sh
go install github.com/0mega24/tandem/cmd/tdm@latest   # needs Go 1.27
```

## From source

```sh
git clone https://github.com/0mega24/tandem && cd tandem
make build && ./bin/tdm version   # enters the Nix dev shell when needed
make install                      # to ~/.local/bin (PREFIX=... to change)
```

Without Nix, `make build DEV=` uses the Go on your PATH. `nix build` makes the Nix package in
`result/bin/tdm`.

## Home Manager

```nix title="flake.nix"
inputs.tandem = {
  url = "github:0mega24/tandem";
  inputs.nixpkgs.follows = "nixpkgs";
};
```

```nix title="home.nix, with access to inputs"
imports = [ inputs.tandem.homeManagerModules.default ];
programs.tandem = {
  enable = true;
  settings.discovery.root_dir = "~/repos";
};
```

The module also adds the shell function `tcd <space>`, which changes to the folder of a space.
It is on by default for bash, zsh and fish. All options are in the
[module](../nix/hm-module.nix).

## NixOS

With the same flake input:

```nix title="configuration.nix"
imports = [ inputs.tandem.nixosModules.default ];
programs.tandem = {
  enable = true;
  settings.discovery.root_dir = "~/repos";
};
```

The settings go in `/etc/xdg/tandem/config.toml`. A user config overrides them. All options
are in the [module](../nix/nixos-module.nix).
