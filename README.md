# rthaines211/homebrew-tap

Homebrew formulae for [Gutter](https://getgutter.app).

## Gutter Server

A self-hosted comic library server for the Gutter reader on iPad and iPhone.

```sh
brew install rthaines211/tap/gutter-server
```

Then edit `$(brew --prefix)/etc/gutter-server.yaml` (set your comics folder and a password) and start it:

```sh
brew services start gutter-server
```

Open http://localhost:8081, then add `http://<this computer>:8081` in Gutter.
Source and docs: https://github.com/rthaines211/gutter-server
