# Noahhhi Homebrew Tap

## Install HoRNDIS Userspace

```sh
brew install --cask noahhhi/tap/horndis
```

The Cask downloads the prebuilt universal `.pkg`; HoRNDIS does not compile
locally. One standard Installer authorization installs `/Applications/HoRNDIS
Status.app`, the `horndis` command, `man horndis`, and the persistent network
service. Macs without Homebrew can use the identical release `.pkg` directly.

If the menu app has been quit, reopen it from Applications or run:

```sh
horndis start
```

Project documentation and troubleshooting: [HoRNDIS Userspace](https://github.com/noahhhi/HoRNDIS-Userspace).

For a `brew bundle` `Brewfile`:

```ruby
tap "noahhhi/tap"
cask "horndis"
```

## Documentation

`brew help`, `man brew` or check [Homebrew's documentation](https://docs.brew.sh).

## Checking a Cask update

GitHub Actions tests pull requests from forks. Before pushing a maintainer
update, run these checks on a Mac with the updated tap installed.

```sh
brew style --cask noahhhi/tap/horndis
brew audit --cask --strict --online noahhhi/tap/horndis
brew fetch --cask noahhhi/tap/horndis
```
