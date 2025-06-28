JJUI loads configuration on start up from the system's config directory. 

* MacOS: `~/Library/Application Support/jjui/config.toml`
* Linux: `~/.config/jjui/config.toml`
* Windows: %AppData%/jjui/config.toml (Might have to manually create folder).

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

You can find the default configuration in the repo here: https://github.com/idursun/jjui/blob/main/default-config.toml