# homebrew-alacritty

My Homebrew tap for [Alacritty](https://github.com/alacritty/alacritty) on Apple Silicon Macs. A weekly GitHub Action keeps it on the latest release.

## Install

```sh
brew tap ntrezowan/alacritty
brew install --cask ntrezowan/alacritty/alacritty-custom
```

## Upgrade

```sh
brew update
brew upgrade --cask alacritty-custom
```

## Uninstall

```sh
brew uninstall --cask alacritty-custom
brew untap ntrezowan/alacritty
```

## Notes

- Homebrew's own `alacritty` cask is disabled. This one is named `alacritty-custom` to avoid a name conflict, but it installs the official release.
- The app is not notarized, so macOS blocks the first launch. Allow it in System Settings → Privacy & Security → Open Anyway, or run:

  ```sh
  xattr -rd com.apple.quarantine /Applications/Alacritty.app
  ```

- `brew uninstall --cask --zap alacritty-custom` also removes `~/.config/alacritty`.
