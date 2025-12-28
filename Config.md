# 🎨 Theme Customization

SSHM allows you to fully customize the Terminal UI theme using a configuration file.
If no configuration file is found or if any value is invalid, SSHM will safely fall back to the built-in Zenburn theme.


### Theme Configuration File Location

Place your theme file here:

```toml
~/.config/sshm/theme.toml
```


### Available Theme Options

```
Key	Description
bg	Background color
fg	Foreground (main text) color
accent	Highlight / Primary action color
muted	Secondary / Subtle text color
```

All colors must be provided in hexadecimal format #RRGGBB.

Example:

```
# ~/.config/sshm/theme.toml

bg = "#282828"
fg = "#dcdccc"
accent = "#b5bd68"
muted = "#a0a0a0"
```

### Tip: Validate colors online

Before writing your theme, you can test color combinations on websites like:
- https://coolors.co
- https://colorhunt.co
- https://colorpicker.me