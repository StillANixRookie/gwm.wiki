[[/images/scrot.png|screenshot]]

# Configuration

## Set-up

Make sure the repo is in your `~/.config`, and add `~/.config/gwm/bin` to your
`$PATH`.

## Start-up daemons

Add `gwmlstn &` to your `~/.xinitrc` or `~/.xprofile`. Also add `gwmpulse &` if
you wan the focussed window border to pulse. The colours that `gwmpulse` uses
are taken from `~/.config/gwm/bin/pulsecolors`, so can be changed.

## `config` file

Variables that are used by the scripts in `~/.config/gwm/bin` are all set in
`~/.config/gwm/config`, which can be `source`d by one of the scripts, or
`gwmget <variable>` can be used to extract a single variable.

My `config`:

```sh
TOPPAD=30
LEFTPAD=100
RIGHTPAD=100
BOTTOMPAD=0
BORDER=4
GAP=20
FSFL=$HOME/.config/gwm/fullscreen
SBARSTACK=$HOME/.config/gwm/sbarstack
SBARFOCUS=$HOME/.config/gwm/sbarfocus
SBARMAJOR=$HOME/.config/gwm/sbarmajor
SBARMINOR=$HOME/.config/gwm/sbarminor
SBARCONF=$HOME/.config/gwm/sbarconf
```

# The scripts

|              |     |
|:------------ |:--- |
| `gwmdeet`    | Get class, instance, name of given `<WID>` |
| `gwmfocus`   | Put `<WID>` at the top of the stack and focus it |
| `gwmfull`    | Make `<WID>` fullscreen |
| `gwmget`     | Get a variable from `~/.config/gwm/config` |
| `gwmgrid`    | The same as the `corner` script that other wmutils people use. |
| `gwmlstn`    | `wew` (window event viewer) parser |
| `gwmpulse`   | Pulse the focussed window border |
| `gwmrel`     | Stop/start/reload all daemon scripts, eg. `gwmlstn` and `gwmpulse` |
| `gwmsbar`    | The script that controls what happens to new windows |
| `gwmtest`    | Used by `gwmlstn` to tell `gwmsbar` where to put new windows |
| `gwmunder`   | Print `<WID>` of window under the cursor |
| `gwmwmenu`   | Rofi menu of windows |

Browse the sidebar for more info on these scripts.
