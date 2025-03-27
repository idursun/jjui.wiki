JJUI loads configuration on start up from the system's config directory. 

You can edit the configuration by passing the `--config` argument.

```bash
jjui --config
```

Default configuration is

```toml
[keys]
  up = ["up", "k"]
  down = ["down", "j"]
  apply = ["enter"]
  cancel = ["esc"]
  toggle_select = [" "]
  new = ["n"]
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
  [keys.rebase]
    mode = ["r"]
    revision = ["r"]
    source = ["s"]
    branch = ["B"]
    after = ["a"]
    before = ["b"]
    onto = ["d"]
  [keys.details]
    mode = ["l"]
    close = ["h"]
    split = ["s"]
    restore = ["r"]
    diff = ["d"]
    select = ["m", " "]
  [keys.preview]
    mode = ["p"]
    scroll_up = ["ctrl+p"]
    scroll_down = ["ctrl+n"]
    half_page_down = ["ctrl+d"]
    half_page_up = ["ctrl+u"]
    toggle_focus = ["tab"]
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

[preview]
  extra_args = []
```