JJUI loads configuration on start up from the system's config directory. 

* MacOS: `~/Library/Application Support/jjui/config.toml`
* Linux: `~/.config/jjui/config.toml`
* Windows: I yet to check this one.

You can edit the configuration in your `$EDITOR` by passing the `--config` argument:

```bash
jjui --config
```
### Key bindings

Key binding support is limited by the key handling capabilities of the terminal emulator you are using.

**Note**: Order of the modifiers matter; for example `ctrl+alt+up` is read as `alt+ctrl+up`, so `alt` should come before `ctrl`.

**Note**: `shift` combined with letters is not supported by the underlying library that `jjui` is using for rendering and key handling. So, `ctrl+shift+f` is read as `ctrl+f`. However, `shift+f` can be defined as `F`, and it should work.

### Colours

Highlight colour can be configured through `ui.highlight_dark` and `ui.highlight_light` configuration options. ANSI, ANSI256 and True Color values are supported. Dark or Light is chosen based on the theme you are using. 

For example; Screen recordings are using Dracula theme with `ui.highlight_dark = '0'` configuration.

### Default configuration

```toml
[keys]
  up = ["up", "k"]
  down = ["down", "j"]
  apply = ["enter"]
  cancel = ["esc"]
  toggle_select = [" "]
  new = ["n"]
  commit = ["c"]
  refresh = ["ctrl+r"]
  abandon = ["a"]
  diff = ["d"]
  quit = ["q"]
  help = ["?"]
  describe = ["D"]
  edit = ["e"]
  diffedit = ["E"]
  absorb = ["A"]
  split = ["s"]
  squash = ["S"]
  undo = ["u"]
  evolog = ["v"]
  revset = ["L"]
  quick_search = ["/"]
  quick_search_cycle = ["'"]
  custom_commands = ["x"]
  [keys.rebase]
    mode = ["r"]
    revision = ["r"]
    source = ["s"]
    branch = ["B"]
    after = ["a"]
    before = ["b"]
    onto = ["d"]
    insert = ["i"]
  [keys.details]
    mode = ["l"]
    close = ["h"]
    split = ["s"]
    restore = ["r"]
    diff = ["d"]
    select = ["m", " "]
    revisions_changing_file = ["*"]
  [keys.preview]
    mode = ["p"]
    scroll_up = ["ctrl+p"]
    scroll_down = ["ctrl+n"]
    half_page_down = ["ctrl+d"]
    half_page_up = ["ctrl+u"]
    expand = ["ctrl+h"]
    shrink = ["ctrl+l"]
  [keys.bookmark]
    mode = ["b"]
    set = ["B"]
    delete = ["d"]
    move = ["m"]
    forget = ["f"]
    track = ["t"]
    untrack = ["u"]
  [keys.git]
    mode = ["g"]
    push = ["p"]
    fetch = ["f"]
  [keys.oplog]
    mode = ["o"]
    restore = ["r"]

[ui]
  highlight_light = "#a0a0a0"
  highlight_dark = "#282a36"
  auto_refresh_interval = 0

[preview]
  extra_args = []
  show_at_start = false
  width_percentage = 50.0
  width_increment_percentage = 5.0

[oplog]
  limit = 200

[custom_commands]
```