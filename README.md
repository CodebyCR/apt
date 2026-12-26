# apt repository for Wings

Installs the command-line tool of [Wings](https://github.com/CodebyCR/Wings), a framework for desktop apps in Swift, on
Debian 12 or later and Ubuntu 22.04 or later (amd64, arm64).

```sh
sudo mkdir -p /etc/apt/keyrings
sudo curl -fsSL -o /etc/apt/keyrings/wings.gpg https://codebycr.github.io/apt/wings.gpg
echo "deb [signed-by=/etc/apt/keyrings/wings.gpg] https://codebycr.github.io/apt stable main" | sudo tee /etc/apt/sources.list.d/wings.list
sudo apt update
sudo apt install wings
```

Update with `sudo apt update && sudo apt upgrade`. Building apps also needs a Swift toolchain from
[swift.org](https://www.swift.org/install).

The signing key's fingerprint is `40D3 5CB7 0789 5DAA 609E  DED8 A680 44C1 BA52 683C`.

## Publishing a release

Write the version of a published Wings release into `VERSION` and push to `main`. The workflow builds the packages from
that release with Wings' `Scripts/build-apt-repository.sh`, signs the index, tries to install it and publishes it to
GitHub Pages. The secret key is `APT_SIGNING_KEY` in the environment `github-pages`.

Please report problems in the [Wings repository](https://github.com/CodebyCR/Wings/issues).
