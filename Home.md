Welcome to the julia2nix wiki! This currently contains some notes on specific Julia packages and how to get them to work with Nix.

# GR.jl

GR.jl doesn't use `Artifacts.toml` yet, and tries to download a release of the GR library. I've gotten it to work by providing GR as a `makeWrapper` arg, like this:

```nix
# gr.nix file in your depot folder
with import <nixpkgs> {};

let
  src = fetchTarball {
    url = https://gr-framework.org/downloads/gr-0.53.0-Debian-x86_64.tar.gz;
    sha256 = "0i9b875d02rkw1qgn2vgq4mwyg0fzklbgfj4yhxg0grj44sjk2ha";
  };

in

runCommand "gr-0.53.0" { inherit src; } ''
  mkdir -p $out
  cp -r $src/. $out
''
```

Then, in the `makeWrapper` call in your `default.nix`, add `--set GRDIR ${gr}`.






