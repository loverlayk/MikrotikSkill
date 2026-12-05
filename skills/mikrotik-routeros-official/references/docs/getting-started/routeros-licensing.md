# RouterOS License Keys

> How RouterOS licensing works on MikroTik hardware, x86 and Cloud Hosted Router (CHR): the Software ID and the System ID, how to see the license of a router, and the guide for each platform.

# RouterOS License Keys

Every RouterOS installation runs at a license level, which sets a few limits: on MikroTik hardware
and x86, for example, the number of tunnels and HotSpot users; on Cloud Hosted Router (CHR), the
interface speed and the cloud services.

A license is bound to an identifier of the installation:

- **Software ID** is used for MikroTik hardware (RouterBOARD) and x86 systems.
- **System ID** is used for CHR.

How you get a license depends on the platform:

| Platform | Identifier | How it is licensed | Guide |
| :-- | :-- | :-- | :-- |
| MikroTik hardware | Software ID | License preinstalled; a higher level can be bought | [MikroTik hardware licensing](mikrotik-hardware/) |
| x86 (PC) | Software ID | 24-hour trial, then a free demo license or a bought license key pasted into the router | [x86 licensing](x86/) |
| CHR | System ID | Free level by default; trial and paid levels through a MikroTik.com account | [CHR licensing](chr/chr-licensing/) |

## Check the license of a router

The [`/system/license`](../../cli-reference/system/license/) menu shows the identifier and the license
level. The same information is in the License menu of [WinBox](../../management-tools/winbox/) and
[WebFig](../../management-tools/webfig/).

On MikroTik hardware, `nlevel` is the license level number and `features` lists extra licensed
features:

```text
[admin@MikroTik] > /system/license/print
  software-id: ABCD-1234
       nlevel: 5
     features:
```

On CHR, `level` is the CHR license level:

```text
[admin@MikroTik] > /system/license/print
  system-id: HDlXorQ3f7L
      level: free
```

## Installation guides

- [Netinstall](../installation-and-upgrade/netinstall/): reinstall or recover RouterOS on MikroTik
  hardware.
- [x86 installation](../installation-and-upgrade/install/x86-installation/): x86 installation from a
  USB drive or with Netinstall.
- [CHR installation](../installation-and-upgrade/install/chr-installation/): CHR on the supported
  virtualization and cloud platforms.
