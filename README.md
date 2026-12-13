# Using `shell.nix` to manage project tools

A `shell.nix` file sits at the root of a project and describes the tools it needs. One command drops you into an environment with those tools, without installing them permanently on your system.

- **No conflicts:** each project has its own tools and versions.
- **Reproducible:** anyone with Nix gets the same environment (especially when you [pin nixpkgs](#pinning-nixpkgs)).
- **Clean system:** no need to add every project's tools to `configuration.nix` or Home Manager.

## Getting started

Create a `shell.nix` file in the project directory:

```nix
{ pkgs ? import <nixpkgs> {} }:

pkgs.mkShell {
  # Tools available inside the environment
  packages = with pkgs; [
    gcc
    gnumake
    gdb
  ];

  # Commands run on entering the shell
  shellHook = ''
    echo "Project environment ready"
    gcc --version | head -n 1
  '';
}
```

Then, from the same directory:

```bash
nix-shell          # enter the environment
exit               # leave it
```

## Useful commands

| Command | What it does |
|---|---|
| `nix-shell` | Reads `shell.nix` and enters the environment |
| `nix-shell --run "make"` | Runs a command inside the environment, then exits |
| `nix-shell --command zsh` | Uses `zsh` instead of `bash` |
| `nix-shell --pure` | Hides most of your system tools, to check you haven't missed a dependency |
| `nix-shell -p jq tree` | Quick temporary environment with no file |

To find a package name, use `nix search nixpkgs <name>` or <https://search.nixos.org/packages>.

## Ready-made examples

Each example is a complete `shell.nix` file.

### C / C++

```nix
{ pkgs ? import <nixpkgs> {} }:

pkgs.mkShell {
  packages = with pkgs; [ gcc gnumake cmake gdb valgrind clang-tools ];
}
```

`clang-tools` provides the `clangd` language server, handy with LSP in Neovim.

### Python

```nix
{ pkgs ? import <nixpkgs> {} }:

pkgs.mkShell {
  packages = [
    (pkgs.python3.withPackages (ps: with ps; [ numpy matplotlib pytest ]))
    pkgs.pyright
  ];
}
```

### Java

```nix
{ pkgs ? import <nixpkgs> {} }:

pkgs.mkShell {
  packages = with pkgs; [ jdk maven jdt-language-server ];
}
```

### Web development

```nix
{ pkgs ? import <nixpkgs> {} }:

pkgs.mkShell {
  packages = with pkgs; [ nodejs typescript typescript-language-server ];

  # Project-specific environment variable
  NODE_ENV = "development";
}
```

## Pinning nixpkgs

`<nixpkgs>` differs from one machine to another. To set the source inside the project:

```nix
{ pkgs ? import (fetchTarball
    "https://github.com/NixOS/nixpkgs/archive/nixos-26.05.tar.gz") {} }:

pkgs.mkShell {
  packages = [ pkgs.gcc ];
}
```

A branch name (`nixos-26.05`) still receives updates. For an exact pin, replace it with a full commit hash.

## Automatic activation with direnv

Instead of typing `nix-shell` every time, `direnv` activates the environment as soon as you enter the directory.

Add this to your Home Manager configuration:

```nix
programs.direnv = {
  enable = true;
  nix-direnv.enable = true;  # faster caching, protects the shell from garbage collection
};
```

Your shell should also be managed by Home Manager (e.g. `programs.bash.enable` or `programs.zsh.enable`) so that `direnv` can hook into it.

Run `home-manager switch` (or `nixos-rebuild switch` if Home Manager is a NixOS module), then in the project directory:

```bash
echo "use nix" > .envrc
direnv allow
```

You stay in your usual shell: the tools appear automatically and disappear when you leave the directory. Note that `direnv` carries over environment variables, not aliases or shell functions.

## With Flakes

You can reuse the same `shell.nix` inside a `flake.nix`:

```nix
{
  inputs.nixpkgs.url = "github:NixOS/nixpkgs/nixos-26.05";

  outputs = { nixpkgs, ... }:
    let
      system = "x86_64-linux";
      pkgs = nixpkgs.legacyPackages.${system};
    in {
      devShells.${system}.default = import ./shell.nix { inherit pkgs; };
    };
}
```

```bash
git add flake.nix shell.nix   # in a git repo, flakes ignore untracked files
nix develop
```

Here `flake.lock` pins the nixpkgs version, so `fetchTarball` isn't needed. With `direnv`, write `use flake` instead of `use nix`.

## Tips

- Commit `shell.nix` and `.envrc` (and `flake.lock` if present).
- Add `.direnv/` to `.gitignore`.
- Never put passwords or keys in these files.
