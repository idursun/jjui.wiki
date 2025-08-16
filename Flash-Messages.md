# Flash Messages

The "flash messages" feature in `jjui` provides instant feedback for commands executed within the UI. When you run a `jj` command, its output is displayed as a flash message in the bottom-right corner of the Revisions view.

## Behavior

- **Success Messages:**
  - If the command completes successfully, the message is shown for 4 seconds and then automatically dismissed.
- **Error Messages:**
  - If the command fails, the error message remains visible (sticky) until you dismiss it manually by pressing `esc`.

## Purpose

Flash messages help you quickly see the result of your actions without interrupting your workflow. They ensure that important errors are not missed, while successful feedback disappears automatically.