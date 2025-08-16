# Details

Pressing `l` (as in going right into details of a revision) will open the details view of the revision you selected.

![GIF](https://github.com/idursun/jjui/wiki/gifs/jjui_details_diff.gif)

In this mode, you can:
 - Leave the details mode using `h`
 - Split selected files using `s`
 - Restore selected files using `r`
 - View diff of the highlighted file by pressing `d`
 - Change revset to `files(name of the selected file)` using `*`, effectively showing all revisions that touched that file.
 - Use `J` to jump to the parent revision
 - Use `K` to jump to the child revision

You can toggle file selection using `m` or `space` keys.

## Showing diff
You can press `d` to show the diff of the selected file.

## Splitting files in a revision
Pressing `s` splits the selected files into two revisions:
 - Selected files stay in the current revision.
 - Unselected files move to a new revision.

If no file is selected, the currently highlighted file will be split.

![GIF](https://github.com/idursun/jjui/wiki/gifs/jjui_details_split.gif)

## Restoring files in a revision
Pressing `r` restores the selected files to its previous state. (i.e. discard changes).

![GIF](https://github.com/idursun/jjui/wiki/gifs/jjui_details_restore.gif)

## Show revisions that touched the file
Pressing `*` will change the revset to `files(highligted file name)`; effectively showing all revisions that touched that file.

<img width="912" alt="image" src="https://github.com/user-attachments/assets/ab33ae31-a9cb-4721-bf1c-ff72f1319bb7" />

## Conflict Markers

The details view shows conflict markers next to files that have conflicts. This makes it easy to identify and resolve conflicted files directly from the details panel.

## Overriding Default Revset and Log Format

By default, jjui reads and uses the default revset and log format as configured in jj. You can override these values in your configuration file:

```toml
[revisions]
template = 'builtin_log_compact' # overrides jj's templates.log
revset = ""  # overrides jj's revsets.log
```

This allows you to customize how revisions and logs are displayed in jjui, independent of your jj configuration.
