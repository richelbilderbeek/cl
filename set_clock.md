# Set the clock format

I like the clock in the top bar of Ubuntu to show the date,
time, day of the week and week number:

```text
2026-12-31 08:09 Thursday week 53
```

Ubuntu has no setting for this,
so this uses the extension
[`Panel Date Format`](https://extensions.gnome.org/extension/1462/panel-date-format/).

## Steps

Install the extension, then click 'Install' in the window that appears:

```bash
gdbus call --session --dest org.gnome.Shell.Extensions --object-path /org/gnome/Shell/Extensions --method org.gnome.Shell.Extensions.InstallRemoteExtension "panel-date-format@keiii.github.com"
```

Set the format:

```bash
sudo apt install -y dconf-cli
dconf write /org/gnome/shell/extensions/panel-date-format/format "'%Y-%m-%d %H:%M %A week %V'"
```

## The clock does not change

Enable the extension:

```bash
gnome-extensions enable panel-date-format@keiii.github.com
```

If that does not help, log out and log in again.

## Format

Code|Meaning             |Example
----|--------------------|------------
`%Y`|Year                |`2026`
`%m`|Month               |`12`
`%d`|Day of the month    |`31`
`%H`|Hour, 24-hour clock |`08`
`%M`|Minute              |`09`
`%A`|Day of the week     |`Thursday`
`%V`|Week number         |`53`

The day of the week is shown in the language of the system.

## Undo

```bash
gnome-extensions disable panel-date-format@keiii.github.com
```
