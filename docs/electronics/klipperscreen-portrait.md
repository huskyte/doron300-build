# KlipperScreen portrait display

The Doron300's 7-inch TFT_V0.4 display runs at **480 × 800** in portrait orientation. KlipperScreen uses the `DoronOrange` theme, with an anthracite background and `#FA6831` orange accents.

The Allwinner R818 host runs Linux 4.9.191 with Xorg 1.20.11 and `xf86-video-fbdev` 0.5.0. The panel's native framebuffer is 800 × 480 with a 2,400-byte stride. Although the kernel reports 32 bits per pixel, that stride corresponds to packed 24-bit pixels. The stock driver's 32-to-24-bit copy path skips rotation. A 32-bit mode request left the stride unchanged.

A direct frame test confirmed that the panel can show a complete rotated image. The working custom module combines 90° rotation and the 32-to-24-bit copy. Xorg uses `Rotate "CW"` for this installation. The direction was selected by checking the test pattern on the mounted panel.

| Setting | Value |
| --- | --- |
| Xorg configuration | `/etc/X11/xorg.conf.d/90-doron-screen.conf` |
| Custom module | `/opt/doron-fbdev-portrait/drivers/fbdev_drv.so` |
| Touch input | `gt9xx_ts`, libinput |
| Touch calibration matrix | `0 1 0 -1 0 1 0 0 1` |
| KlipperScreen theme | `DoronOrange` |

Image and touch were checked at the installed panel on December 15, 2026. After a complete host reboot, Xorg loaded the custom module and touch matrix, KlipperScreen again reported 480 × 800, and the display was checked at the printer. Kalico returned to standby with both 50-pixel lighting strips loaded.

## Return to landscape

Disable the display-specific Xorg file and restart KlipperScreen. The stock Xorg module is still installed.

```sh
sudo mv /etc/X11/xorg.conf.d/90-doron-screen.conf \
  /etc/X11/xorg.conf.d/90-doron-screen.conf.disabled
sudo systemctl restart KlipperScreen
```
