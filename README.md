# tumbler

The releases of tumbler, a safe opened by its clicks, for the terminal from [usr.games](https://usr.games). Its page is [usr.games/tumbler](https://usr.games/tumbler), where it also plays in the browser.

This repository holds what a player downloads, and none of the game's source.

## Install

With [tty1](https://usr.games/tty1), the usr.games launcher:

```
tty1 install tumbler
```

Or by hand, from the [latest release](https://github.com/usrgames/tumbler.6/releases/latest): take the archive for your system, `tumbler_OS_ARCH.tar.gz` (`darwin` or `linux`, `arm64` or `amd64`, or `windows`, `amd64` only), with `manifest.json` and `manifest.json.sig`. Check them as [KEYS.md](https://github.com/usrgames/usr.games/blob/main/KEYS.md#check-a-release-by-hand) says, then unpack the archive and run `./tumbler`.

It needs a terminal of 80 columns by 24 rows or more.

## How to play

The manual page holds the rules and the keys: `tty1 man tumbler`. It comes in the archive too, as `tumbler.6`.

## Report a fault

[Open an issue](https://github.com/usrgames/tumbler.6/issues/new) here. Say what you did, what happened, which terminal you use, and what `tumbler -version` prints.

## License

You may download tumbler, install it and play it, free of charge; [LICENSE](LICENSE) is the whole of what it allows. [NOTICES](NOTICES) holds the licences of Go and of the modules the game is built from.
