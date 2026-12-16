# ADAPTIVE OMP
Oh My Posh theme following system color scheme.

Designed to work with my [fish setup](https://github.com/ToneAr/.fish).

## Preview
Wide terminal: git status and user on the first line, the full path on its own
line, toolchain versions on the right.

![blue-sample](./resources/images/blue-sample.png)

Medium terminal: long paths fold their middle folders (the git repository root is
always kept) and a failed command shows its exit code.

![purple-sample](./resources/images/purple-sample.png)

Narrow terminal: the right-hand side is dropped and git collapses to a short
branch name plus a dirty marker.

![red-sample](./resources/images/red-sample.png)

![yellow-sample](./resources/images/yellow-sample.png)

## Layout
The prompt is always three lines, so long paths never push the cursor off screen:

```
╭─ [os │ shell]  user  branch ≡ ✎ ?2 ☑ +1                 ⧗ 3.2s  ◷ 12:45  ▮ 80%
├─ [~ › repos › project › src]                                       ⬢ 22.1.0
╰─ ✕ 1 ❯
```

| Line | Left | Right |
| ---- | ---- | ----- |
| 1 | OS + shell pill, user (and host over SSH), git branch and status | slow-command duration (over 500ms), clock, battery |
| 2 | current path | node / python / rust / go versions |
| 3 | exit code of the last command (on failure) and the input marker | |

The right-hand blocks are hidden rather than wrapped when they don't fit.

### Adapting to terminal width
| Width | Behaviour |
| ----- | --------- |
| 120+ columns | path shown up to 96 characters before middle folders fold to `⋯` |
| 80-119 columns | path folds beyond 60 characters |
| under 80 columns | path folds beyond 32 characters |
| under 60 columns | user name hidden; git shows a 16-character branch name with a `●` dirty marker |
| under 50 columns | clock and battery hidden |

In fish, zsh, PowerShell and cmd, previous prompts collapse to a single `❯`
(transient prompt) to keep scrollback compact.

## Environment Setup
This theme expects the following environment variables to be set, all as
hex strings:

### Windows
Add this to your $PROFILE to define the required accent environment variables:
```
$accentValue = Get-ItemProperty -Path 'HKCU:\\SOFTWARE\\Microsoft\\Windows\\DWM' -Name 'AccentColor' -ErrorAction SilentlyContinue
    if ($accentValue) {
      $abgr = $accentValue.AccentColor
      $r = $abgr -band 0xFF
      $g = ($abgr -shr 8) -band 0xFF
      $b = ($abgr -shr 16) -band 0xFF
      $hex = '#' + '{0:x2}{1:x2}{2:x2}' -f $r, $g, $b
      
      # Calculate dimmed version (70% brightness)
      $dimR = [int][Math]::Floor($r * 0.7)
      $dimG = [int][Math]::Floor($g * 0.7)
      $dimB = [int][Math]::Floor($b * 0.7)
      $hexDim = '#' + '{0:x2}{1:x2}{2:x2}' -f $dimR, $dimG, $dimB
      
      [System.Environment]::SetEnvironmentVariable('ACCENT_COLOR', $hex, 'Process')
      [System.Environment]::SetEnvironmentVariable('ACCENT_DIM', $hexDim, 'Process')
    }
```

| Variable Name | Description |
| ------------- | ----------- |
| ACCENT_COLOR  | Main accent color |
| ACCENT_DIM    | Dimmed accent color |
| ACCENT_FONT   | Font color to be used over ACCENT_COLOR |
| ACCENT_DIM_FONT | Font color to be used over ACCENT_DIM |

Any variable left unset falls back to the One Dark colours in the theme's palette.
Icons need a [Nerd Font](https://www.nerdfonts.com/).
