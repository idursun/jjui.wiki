# Details

Pressing `l` (as in going right into details of a revision) will open the details view of the revision you selected.

![GIF](https://github.com/idursun/jjui/wiki/gifs/jjui_details_diff.gif)

In this mode, you can:
 - Split selected files using `s`
 - Restore selected files using `r`
 - View diffs of the highlighted by pressing `d`

You can toggle file selection using `m` or `space` keys.

## Showing diff
You can press `d` to show the diff of the selected file.

## Splitting files in a revision
Pressing `s` splits the selected files into two revisions:
 - Selected files stay in the current revision.
 - Unselected files move to a new revision.

If no file is selected, the currently highlighted file will be split.

![GIF](https://github.com/idursun/jjui/wiki/gifs/jjui_details_split.gif)

# Restoring files in a revision
Pressing `r` restores the selected files to its previous state. (i.e. discard changes).

![GIF](https://github.com/idursun/jjui/wiki/gifs/jjui_details_restore.gif)
