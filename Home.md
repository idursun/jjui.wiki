# Jujutsu UI

`jjui` is a terminal user interface for working with [Jujutsu version control system](https://github.com/jj-vcs/jj). I have built it according to my own needs and will keep adding new features as I need them. I am open to feature requests and contributions.

## Features

### Core Features
* [Preview](./Preview): View diffs and details of commits and files
* [Details](./Details): Explore files in a commit, with diff, split, and restore capabilities
* [Oplog](./Oplog): View the operation log of your repository
* [Command Execution](./Command-Execution): Execute shell and jj commands directly from `jjui`
* [Custom Commands](./Custom-Commands): Define your own commands with custom keybindings
* [Fuzzy File Finder](./Fuzzy-File-Finder): Fuzzy find on all files and explore changes on them.
* [Ace Jump](./Ace-Jump): Quickly move between revisions using fast key strokes.

### Revision Operations
* [Rebase](./Rebase): Interactive rebase of commits
* [Absorb](./Absorb): Automatically absorb changes into commits
* [Abandon](./Abandon): Remove commits from your history
* [Duplicate](./Duplicate): Copy revisions with interactive UI

### Customization
* [Configuration](./Configuration): How to configure JJUI to your needs
* [Command Line Options](./Command-Line-Options): Customize behavior with command line flags
* [Leader Key](./Leader-Key): Create powerful mnemonic shortcuts with nested keymaps
* [Themes](./Themes): Customize the appearance of the UI with detailed styling options