# Centered Bluetooth

Omarchy's Bluetooth bar widget with its popup centered on the active display.
It also keeps the local keyboard controls: `q` closes the panel, while `gg`
and `G` jump to the first and last selectable rows.

## Install

```sh
omarchy plugin add https://github.com/Kylar514/omabluetooth.center.git --enable
```

The plugin declares `omarchy.bluetooth` as its source, so enabling it replaces
the built-in Bluetooth widget while preserving Omarchy's existing IPC routes.

## Remove

```sh
omarchy plugin remove omabluetooth.center
```

Removing it restores the built-in Bluetooth widget.

## Upstream

This plugin is derived from
[`shell/plugins/panels/bluetooth`](https://github.com/omacom/omarchy/tree/quattro/shell/plugins/panels/bluetooth)
on Omarchy's `quattro` branch. The `upstream` branch mirrors that directory;
automated pull requests merge upstream changes into the customized `master`
branch for review.

## License

MIT. See [LICENSE](LICENSE).
