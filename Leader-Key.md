> Leader key is inspired by vim's Leader, and emacs' hydra/which-key/transient.

Leader is a prefix key that allows navigating a tree of keymaps where leafs are actions to be performed in the UI as if the user typed them directly. 

When Leader is activated (default keybinding is backslash: `\`), the user can navigate a keymap tree using single letter keystrokes. Actions are leafs on this tree and represent key sequences sent to the UI.

Leader keymaps represent mnemonic shortcuts that can do anything that is possible via jjui key-bindings, and allow user defined workflows that fit each person's mental model.

---

### Leader configuration (on your [config.toml](https://github.com/idursun/jjui/wiki/Configuration))

Leader keymaps are configured via the `leader` table.

> [!IMPORTANT]
> Each entry is identified by an alphanumeric `key-sequence`, and contains a `help` message and optionally an array of keys to `send` into the UI.

The most basic example could be a Leader key `h` that sends `?` into the main UI.

From the main UI, use the following key sequence to invoke it: `\` `h`

```toml
[leader.h]
help = "Help"
send = ["?"]
```

More interesting are nested keymaps:

```toml
[leader.m]
help = "Main bookmark"

[leader.mn]
help = "New at main@origin"
send = ["L", "main@origin", "enter", "/main", "enter", "L", "enter", "n"]

[leader.mp]
help = "Set main bookmark and push"
send = ["b/move main", "down", "enter", "gp", "enter"]
```

In this example, `leader.m` does not have a `send` sequence, it is only used to set a `help` message for the `m` keymap. 

> [!IMPORTANT]
> Each element of the `send` array is either a [tea.keyName](https://github.com/charmbracelet/bubbletea/blob/b224818d994537a25de86e2658fb9f437ea0baf4/key.go#L261) like `enter`, `ctrl+s`, `down`, etc. or a custom string sent directly into the UI.  

From the main UI, entering the following key sequence: `\mp` will invoke the `Set main bookmark and push` action, effectively
sending the configured keys into jjui's event loop as if typed by the user:

Our `\mp` example does the following:
- `b/move main`: `b` opens bookmarks menu. `/` start search. `move main` search for "move main".
- `down`, `enter`: select the first result and execute (sets the bookmark).
- `g`, `p`, `enter`: `g` opens Git menu, `p` selects push operations. executes the default `jj git push`. 


## Contribute Leader keys that might be useful to others.

```toml

# Edit a particular file on a given change. From details view: `\e`.
[leader.e]
help = "Edit current file"
send = [ "$", "jj edit $change_id && vim $file", "enter" ]

```