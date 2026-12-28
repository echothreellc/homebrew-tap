# Echo Three Homebrew tap

Install [OmaRPN](https://github.com/echothreellc/omarchy-omarpn) on an Apple silicon Mac
to use a scientific reverse Polish notation calculator in Terminal.app.
Homebrew builds the CLI and TUI from source.

```sh
brew install echothreellc/tap/omarpn
omarpn-cli 6 7 '*'
omarpn-tui
```

The calculation prints `42`. To try a shared session, run `omarpn-cli`,
enter `1/3`, then `/quit`. Start `omarpn-tui` to see the exact fraction.
Press Ctrl+D at an empty prompt to quit.

See the [Mac manual](https://github.com/echothreellc/omarchy-omarpn/blob/main/docs/manual/macos.md)
for clipboard shortcuts and session storage.
[Report a calculator issue](https://github.com/echothreellc/omarchy-omarpn/issues).
