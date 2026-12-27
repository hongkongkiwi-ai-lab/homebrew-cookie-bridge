![Homebrew  /  Moved · cookie-bridge](.github/readme.svg)

# Cookie Bridge Homebrew Tap (retired)

**This tap is retired.** The [shared Homebrew tap](https://github.com/hongkongkiwi-ai-lab/homebrew-tap) now publishes [`cookie-bridge`](https://github.com/hongkongkiwi-ai-lab/homebrew-tap/blob/main/Formula/cookie-bridge.rb) for macOS and Linux.

## First installation

```sh
brew install hongkongkiwi-ai-lab/tap/cookie-bridge
cookie-bridge --version
```

## Moving from this tap

Check `brew info cookie-bridge` first. Run the migration below only if your installed formula came from `hongkongkiwi-ai-lab/cookie-bridge`. Homebrew requires removing that copy before you can untap its source.

```sh
brew uninstall cookie-bridge
brew untap hongkongkiwi-ai-lab/cookie-bridge
brew install hongkongkiwi-ai-lab/tap/cookie-bridge
cookie-bridge --version
```

If you only added the old tap, skip the uninstall step.

[Project documentation](https://github.com/hongkongkiwi-ai-lab/cookie-bridge) · [All formulas](https://github.com/hongkongkiwi-ai-lab/homebrew-tap#formulas)
