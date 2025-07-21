# Preview
You can open the preview window by pressing `p`. 

Preview window displays output of the `jj show` (or `jj op show`) command of the selected revision/file/operation. 

You can specify commands to display the content of different item types in the preview window using the configuration options under the `preview` table in your [configuration file](../Configuration).

For example, to show the summary along with the diff for revisions, and to view the tree at the selected op log entry, you can use the following configuration:
```toml
[preview]
revision_command = ["show", "--color", "always", "--summary", "--git", "-r", "$change_id"]
oplog_command = ["log", "--at-operation", "$operation_id", "--color", "always"]
file_command = ["diff", "--color", "always", "-r", "$change_id", "$file"]
```

The default commands are:
```toml
[preview]
revision_command = ["show", "--color", "always", "-r", "$change_id"]
oplog_command = ["op", "show", "$operation_id", "--color", "always"]
file_command = ["diff", "--color", "always", "-r", "$change_id", "$file"]
```

While the preview window is showing, you can press; `ctrl+n` to scroll one line down, `ctrl+p` to scroll one line up, `ctrl+n` to scroll half page down, `ctrl+u` to scroll half page up. 

![GIF](https://github.com/idursun/jjui/wiki/gifs/jjui_preview.gif)

### Configuration

By default preview window has the following configuration:

```toml
[keys.preview]
  mode = ["p"]
  scroll_up = ["ctrl+p"]
  scroll_down = ["ctrl+n"]
  half_page_down = ["ctrl+d"]
  half_page_up = ["ctrl+u"]
  expand = ["ctrl+h"]
  shrink = ["ctrl+l"]
[preview]
  show_at_start = false
  width_percentage = 50.0
  width_increment_percentage = 5.0
  revision_command = ["show", "--color", "always", "-r", "$change_id"]
  oplog_command = ["op", "show", "$operation_id", "--color", "always"]
  file_command = ["diff", "--color", "always", "-r", "$change_id", "$file"]
```