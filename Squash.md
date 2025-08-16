# Squash Operation

The squash operation in `jjui` allows you to combine multiple revisions into a single commit, streamlining your repository history. This feature is accessible directly from the Revisions view and provides interactive options for advanced control.

## How to Activate

- Press `S` in the Revisions view to start the squash operation.
- The cursor will automatically move to the parent of the selected revisions, making it easy to choose the target for the squash.

## Options

- Press `e` to toggle the `--keep-emptied` argument. This option keeps any emptied commits after the squash.
- Press `i` to toggle the `--interactive` argument. This enables interactive mode, allowing you to fine-tune the squash process.

## Workflow

1. Select the revisions you want to squash.
2. Press `S` to activate squash mode.
3. The cursor moves to the parent revision.
4. Use `e` and `i` to set your desired options.
5. Confirm to execute the squash operation.

## Example

- Squash two commits interactively and keep emptied:
  - Select the commits
  - Press `S`
  - Press `e` and `i` to enable both options
  - Confirm to squash

---

For more revision operations, see the [Revisions](./Revisions.md) page.
