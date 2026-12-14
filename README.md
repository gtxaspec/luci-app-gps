# luci-app-gps

A LuCI status page for GNSS receivers managed by [gpsd](https://gpsd.io/). It adds **Status → GPS**.

The page shows roughly what `gpsmon` shows and refreshes every 3 seconds:

- **Position**: fix mode, UTC time, latitude and longitude (DMS and decimal), a link to the position on
  OpenStreetMap, altitude (MSL and ellipsoid), geoid separation, speed, true and magnetic course,
  magnetic variation and climb.
- **Accuracy**: satellites used and visible, H/V/P/T/G/X/Y DOP, gpsd's error estimates and the GST
  error ellipse.
- **Sky view**: a polar plot of the satellites, coloured by constellation and filled when used in the
  fix.
- **Satellites**: system, SVID, PRN, elevation, azimuth, signal strength and whether each one is used.
- **Receiver**: device, driver, line settings, report cycle, gpsd version and the NMEA sentence types
  received.
- **Time synchronisation**: chrony's reference clocks, such as a gpsd SHM refclock, and the source the
  system clock follows. This section appears only when chrony is installed.
- **Raw NMEA**: the most recent sentences.

The page is read-only. The OpenStreetMap entry is a plain link, so the position leaves the router only
when someone clicks it.

## Requirements

- `gpsd`, configured for the receiver in `/etc/config/gpsd`
- `rpcd-mod-ucode`, `ucode-mod-socket` and `ucode-mod-uloop`
- `chrony` (optional)

It works with any receiver that gpsd supports. It was tested on a Gemtek W1700K (AG3352Q receiver on
`/dev/ttyS2` at 921600 baud) running an OpenWrt snapshot with gpsd 3.26.1.

## Layout

| Path | Purpose |
|---|---|
| `htdocs/luci-static/resources/view/gps.js` | The view |
| `root/usr/share/rpcd/ucode/gpsdui` | rpcd ucode plugin providing `ubus call gpsdui status`. It reads one reporting cycle from gpsd's socket (port from the `gpsd` UCI config, default 2947) as a deferred reply, so rpcd is not blocked, and returns the `TPV`, `SKY`, `GST`, `DEVICES` and `VERSION` reports and the recent NMEA lines, plus `chronyc -c` sources and tracking. |
| `root/usr/share/luci/menu.d/luci-app-gps.json` | Menu entry |
| `root/usr/share/rpcd/acl.d/luci-app-gps.json` | ACL: read access to `gpsdui status` only |
| `po/templates/gps.pot` | Translation template |

## Building

The package uses LuCI's `luci.mk`. Copy this directory to `applications/luci-app-gps` in a LuCI
checkout used as a feed, then build it like any other LuCI application:

```sh
make package/luci-app-gps/compile
```

## Translations

Translations are done on [Weblate](https://hosted.weblate.org/engage/openwrt/) once the application is
part of LuCI. After changing strings, regenerate the template from the root of a LuCI checkout:

```sh
./build/i18n-scan.pl applications/luci-app-gps > applications/luci-app-gps/po/templates/gps.pot
```

## License

Apache-2.0, the same as LuCI. See [LICENSE](LICENSE).
