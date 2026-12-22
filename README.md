# OpenWrt router image for the Waveshare CM4-DUAL-ETH-MINI

Custom [OpenWrt](https://openwrt.org/) image for a Raspberry Pi CM4 with eMMC on the [Waveshare CM4-DUAL-ETH-MINI](https://www.waveshare.com/wiki/CM4-DUAL-ETH-MINI), a dual-Gigabit-Ethernet baseboard. The board's gigabit ports are the CM4's own network port (`eth0`) and an RTL8111H on the CM4's PCIe link (`eth1`). It targets [bcm27xx/bcm2711](https://openwrt.org/docs/techref/targets/bcm27xx) (profile `rpi-4`) as a squashfs image and is built with the official [OpenWrt Image Builder](https://openwrt.org/docs/guide-user/additional-software/imagebuilder). [`build.sh`](build.sh) downloads, verifies and extracts the Image Builder, then builds the image.

## Defaults (first boot and after every factory reset)

| Setting | Default |
| --- | --- |
| lan | eth1 (1GbE, RTL8111H on the CM4's PCIe link; board silk `LAN ETH1`), br-lan 10.0.1.1/24, DHCP .100-.249. The RTL8111H has no MAC address of its own and would get a random one on every boot, so the image gives it a fixed one derived from eth0's |
| wan | eth0 (1GbE, CM4 network port/GENET; board silk `WAN ETH0`), DHCP client, [mwan3](https://openwrt.org/docs/guide-user/network/wan/multiwan/mwan3) primary. It carries traffic about 10-15 s after the link comes up, once mwan3 has seen the internet (see [Backup uplinks](#backup-uplinks)) |
| Backup uplinks | Used by mwan3 in this order when wan has no internet: `wanusb` = usb0 (Android USB tethering), `wanusbeth` = eth2 (iPhone USB tethering, a USB Ethernet adapter or an LTE stick in HiLink mode), `wwan` = an LTE modem in QMI or MBIM mode. See [Backup uplinks](#backup-uplinks) |
| IPv6 | Off: wan6 exists with `auto=0`, no RA/DHCPv6 on lan |
| Firewall | Normal router: wan, wan6 and all backup uplinks NATed, inbound rejected; manage from lan (and the tailnet, once Tailscale runs) only |
| Login | LuCI over HTTPS with a self-signed certificate (HTTP redirects to it); no root password until set in LuCI. HDMI/USB keyboard and serial consoles ask for the root password too |
| SSH | Off. Turn it on in LuCI after first boot (see [After installing](#after-installing)) |
| SQM | [Cake](https://openwrt.org/docs/guide-user/network/traffic-shaping/sqm) set up on eth0 but disabled until you enter your line speeds |
| Traffic stats | nlbwmon keeps its database in `/etc/nlbwmon` on flash, so per-device usage survives reboots and sysupgrades. It writes every 12 hours to spare the eMMC (a power cut loses at most the last 12 hours) and stays small |
| Traffic totals | vnstat counts daily and monthly traffic on eth0, br-lan and the backup uplinks (usb0, eth2, wwan0), which shows mobile data use. Its database is in `/etc/vnstat` on flash, saved hourly to spare the eMMC (a power cut loses at most the last hour of counts), and is kept across sysupgrades. LuCI -> Status -> vnStat Traffic Monitor |
| Statistics graphs | collectd with LuCI -> Statistics: CPU, load, memory, temperature, overlay storage, the br-lan and eth0 interfaces, connections and ping (1.1.1.1). The SQM graph is off, see [After installing](#after-installing). Graph data is kept in RAM (`/tmp/rrd`) to spare the eMMC, so the graphs start fresh after a reboot. To keep them, set the data directory to a folder on a mounted drive in Statistics -> Setup |
| Wake-on-LAN | Services -> Wake on LAN can wake a device on the lan by its MAC address |
| DNS | dnsmasq asks Cloudflare (1.1.1.1, 1.0.0.1) as well as the DNS servers the uplink hands out, so names still resolve while a backup uplink is in use |
| Storage | USB drives are mounted automatically under their label (e.g. `/mnt/Backup`). See [USB storage](#usb-storage) |
| Status LED | Green on with the wan link and blinking with wan traffic. Green blinking with the backup uplink's traffic when only a backup has internet. **Green slow blink (1 s on, 1 s off) when no uplink has internet.** Driven by mwan3's tracking ([`cm4-status-led`](files/usr/libexec/cm4-status-led)) via the CM4 `ACT` LED. The red LED is wired straight to 5V, so it is always on |
| UPnP / NAT-PMP | Installed but off. Turn it on in Services -> UPnP IGD & PCP if a console or app needs it |
| Tailscale | Installed but not started. Once it runs, the tailnet can reach the router, the lan and the internet through it. See [Tailscale](#tailscale) |
| Boot config | Wi-Fi and Bluetooth disabled (`dtoverlay=disable-wifi`, `dtoverlay=disable-bt`; [`dtoverlay`](https://www.raspberrypi.com/documentation/computers/config_txt.html)), the CM4's USB 2.0 OTG controller in host mode (`dtoverlay=dwc2,dr_mode=host`), and the board's PWM fan on GPIO19 (`dtoverlay=pwm-gpio-fan,fan_gpio=19`). The RTL8111H's PCIe Gen2 link is enabled by default |
| USB ports | The board has one USB 2.0 Type-A port wired through a USB switch to the CM4's own USB 2.0 OTG controller, which is also what the USB-C port uses for flashing in BOOT mode. OpenWrt leaves that controller off, so the image turns it on in host mode with `dtoverlay=dwc2,dr_mode=host` and `kmod-usb-dwc2`. Without that, the Type-A port gives no power and sees nothing |
| Reset button | The board's Reset button is a hardware reset; there is no software power button |
| eMMC overlay | [`75_grow_rootfs_part`](files/lib/preinit/75_grow_rootfs_part) grows partition 2 to the end of the eMMC before the overlay is created, so the f2fs overlay spans the whole eMMC (about 29 GB on a 32 GB CM4). If the kernel does not pick up the new size, the hook reboots once |

The router defaults are set by [`90-router-defaults`](files/etc/uci-defaults/90-router-defaults), a [uci-defaults](https://openwrt.org/docs/guide-developer/uci-defaults) script. [`03_cm4_network`](files/etc/board.d/03_cm4_network) describes eth1 as lan and eth0 as wan in `/etc/board.json`, which LuCI's port status reads. The failover policy is in [`files/etc/config/mwan3`](files/etc/config/mwan3).

The fan header works automatically, and the NTP-to-RTC hook is harmless without an RTC (the CM4 has none). See [Fan and RTC](#fan-and-rtc).

## Layout

| Path | Contents | In git |
| --- | --- | --- |
| [`build.sh`](build.sh) | Image Builder download/verify/extract, package list, build | yes |
| [`files/`](files) | Files copied into the image (grow hook, board ports, router defaults, mwan3 config) | yes |
| [`keys/`](keys) | OpenWrt's public GPG key that signs the release `sha256sums` | yes |
| `imagebuilder-dl/<version>-bcm2711/` | Downloaded Image Builder archive and the release's `sha256sums` | no |
| `imagebuilder-<version>-bcm2711/` | Extracted Image Builder | no |
| `out/` | Output of the last build, emptied at the start of each run | no |
| `releases/YYYY-MM-DD-HHMM/` | Builds saved with `--release`: images, manifest, checksums, `build-inputs/` | no, back it up separately |

## Prerequisites

On Fedora x86_64:

    sudo dnf install make gcc perl python3 rsync wget unzip zstd tar gzip file curl gnupg2 mtools util-linux perl-FindBin perl-Time-Piece perl-IO-Compress perl-File-Compare perl-Thread-Queue perl-IPC-Cmd

On other distributions, install the equivalent packages. If anything is missing, the Image Builder's prerequisite check names it. You also need about 2 GB of free disk space and access to [downloads.openwrt.org](https://downloads.openwrt.org/releases/).

## Build

    ./build.sh                    # OpenWrt 25.12.7 (default)
    ./build.sh 25.12.8            # another OpenWrt release
    OPENWRT_VERSION=25.12.8 ./build.sh
    ./build.sh --release          # build, then save to releases/YYYY-MM-DD-HHMM/
    ./build.sh -r 25.12.8         # same for another OpenWrt release
    ./build.sh --help

Each run does the following:

1. Fetches the release's `sha256sums` and its signature `sha256sums.asc` once, into `imagebuilder-dl/<version>-bcm2711/`. The source is the [target download folder](https://downloads.openwrt.org/releases/25.12.7/targets/bcm27xx/bcm2711/) of that release. On every run it checks the signature with `gpgv` against the keys in [`keys/`](keys). If the signature is bad or from an unknown key, it deletes both files and stops.
2. Verifies the archive against `sha256sums`. It downloads the archive only if it is missing or corrupt. If a fresh download does not match, the run stops.
3. Extracts the archive to `imagebuilder-<version>-bcm2711/` if that folder does not exist yet.
4. Appends the Wi-Fi/BT-off, USB 2.0 host-mode and fan lines to the boot `config.txt` once, and builds squashfs images only.
5. Empties `out/` and runs `make image` with the `rpi-4` profile, the package list, `files/`, `ROOTFS_PARTSIZE=512` and `EXTRA_IMAGE_NAME=cm4router`. The output goes to `out/`.
6. With `--release`, saves the build to `releases/YYYY-MM-DD-HHMM/` and verifies the checksums there (see [Save a release](#save-a-release)).

**Package list:** packages are added in [`build.sh`](build.sh) with `pkg` lines, grouped by purpose under a comment (base system, hardware, web interface, uplinks, VPN, storage, monitoring, tools). Add to the matching group, or start a new one; never replace the list. A leading `-` excludes a package; the exclusions for Wi-Fi and Attended Sysupgrade are the last group. Keep `mwan3`, `luci-app-mwan3`, the `kmod-usb-net-*` drivers, `usbmuxd`, `uqmi` and `umbim`, because the backup uplinks depend on them. Also keep `kmod-r8169` (the PCIe LAN port), `kmod-usb-dwc2` (the USB 2.0 Type-A port) and `kmod-hwmon-pwmfan` (the fan).

**Check a build:**

    grep -iE "error|cannot|unable|unsatisf" build.log
    command diff <(sort releases/<last>/*.manifest) <(sort out/*.manifest)

## Install

### Upgrade a box that already runs this image (keeps settings)

In LuCI, go to System -> Backup / Flash Firmware and flash `out/*-squashfs-sysupgrade.img.gz`. Or use the [sysupgrade command line](https://openwrt.org/docs/guide-user/installation/sysupgrade.cli) from the PC:

    scp -O out/*-sysupgrade.img.gz root@10.0.1.1:/tmp/up.img.gz
    ssh root@10.0.1.1 sha256sum /tmp/up.img.gz

Compare the checksum with the one for this file in `out/sha256sums`. Only if they match, run:

    ssh root@10.0.1.1 'sysupgrade -T /tmp/up.img.gz && sysupgrade /tmp/up.img.gz'

`sysupgrade -n` discards settings. The message "Partition layout has changed. Full image will be written." is expected: the grow hook runs again before your settings are restored.

OpenWrt runs uci-defaults scripts again after a sysupgrade that keeps settings. [`90-router-defaults`](files/etc/uci-defaults/90-router-defaults) sets `system.@system[0].cm4router_defaults=1` the first time it runs, and does nothing if that marker is already set. So an upgrade never resets your LAN, SSH or other settings. The flip side is that new defaults in a newer image only reach an existing box after a factory reset, or if you add them by hand. The exceptions are [`91-tailscale-routing`](files/etc/uci-defaults/91-tailscale-routing) and [`92-mwan3-initial-state`](files/etc/uci-defaults/92-mwan3-initial-state), which only add what is missing and so run safely on every upgrade.

### Fresh flash over USB (erases the eMMC)

The CM4's eMMC is written from a Linux PC with `rpiboot`, which makes the CM4 show up as a USB disk.

**1. Build rpiboot once.** Use [raspberrypi/usbboot](https://github.com/raspberrypi/usbboot), following its own README:

    sudo dnf install git libusb1-devel pkg-config glibc-devel g++ gcc make       # Fedora
    sudo apt install git libusb-1.0-0-dev pkg-config build-essential             # Debian/Ubuntu
    git clone --recurse-submodules --shallow-submodules --depth=1 https://github.com/raspberrypi/usbboot
    cd usbboot && make

**2. Expose the eMMC as a USB disk.**

1. Power the board off and slide its BOOT switch to ON (see [Waveshare's CM4-DUAL-ETH-MINI notes](https://www.waveshare.com/wiki/CM4-DUAL-ETH-MINI)).
2. Connect the board's USB-C port to the PC with a data cable. In this mode the PC powers the CM4. Waveshare advises leaving other USB devices unplugged, since they can draw too much power for the board to be recognised.
3. In the `usbboot` folder, run `sudo ./rpiboot -d mass-storage-gadget64`. It loads a small Linux onto the CM4, which exports the eMMC as a USB disk a few seconds after `rpiboot` finishes.

**3. Find the eMMC.** This is the important step, because writing to the wrong disk destroys it.

    lsblk -o NAME,SIZE,TRAN,LABEL,PARTUUID
    sudo dmesg | grep -i "Direct-Access"

The eMMC is a new `usb` disk whose size matches your CM4's eMMC (16, 32 or 64 GB), and dmesg lists it as `mmcblk0`. Below, `/dev/sdX` stands for the eMMC. Unmount anything your desktop mounted from it: `sudo umount /dev/sdX?*`.

**4. Optional: back up what is on the eMMC.**

    sudo dd if=/dev/sdX bs=4M status=progress | zstd -T0 -3 -o emmc-backup.img.zst

**5. Write and verify the image.**

    gzip -dc out/*-squashfs-factory.img.gz > /tmp/f.img        # "trailing garbage" warning = image metadata, harmless
    sudo dd if=/tmp/f.img of=/dev/sdX bs=4M conv=fsync status=progress
    sudo cmp -n $(stat -c %s /tmp/f.img) /tmp/f.img /dev/sdX && echo VERIFIED

**6. Boot it.** Unplug the USB-C from the PC and slide BOOT back to OFF. Then connect a 5V/2.5A supply (5V/2A minimum per Waveshare) to the USB-C port, your PC to eth1 (`LAN ETH1`, the RTL8111H port) and the upstream modem or router to eth0 (`WAN ETH0`, the CM4 port).

### After installing

1. Open https://10.0.1.1, accept the warning about the self-signed certificate, and set the root password when LuCI asks for it. Do this before connecting other devices: until then anyone on the lan can log in.
2. **SSH is off by default.** To use it, go to System -> Administration -> SSH Access, tick **Enable Instance**, then Save & Apply. Add your public key under SSH-Keys, and consider turning off password login once the key works.
3. **LuCI uses HTTPS.** HTTP redirects to it. To allow plain HTTP again, untick **Redirect to HTTPS** in System -> Administration -> HTTP(S) Access.
4. If you use SSH and your PC knew an older host key, run `ssh-keygen -R 10.0.1.1`. The key changes after a fresh flash, `sysupgrade -n` or a factory reset.
5. Check that `df -h /overlay` shows almost the whole eMMC (`dmesg | grep grow_rootfs` shows the grow, unless the hook rebooted once, in which case it was logged in the previous boot), and `mwan3 interfaces` shows wan online (it takes 10-15 s after the link comes up). Status -> Overview in LuCI shows the same.
6. Optional: set up SQM in Network -> SQM QoS. Set download and upload to about 90% of your real line speed, tick Enable, then Save & Apply.
7. Optional: once SQM is on, add its graph over SSH. With SQM off, the collector only logs errors, so it is not on by default:

        uci set luci_statistics.sqm=collectd_exec_input
        uci set luci_statistics.sqm.cmduser='nobody'
        uci set luci_statistics.sqm.cmdgroup='nogroup'
        uci set luci_statistics.sqm.cmdline='/usr/libexec/collectd/sqm_collectd.sh eth0 ifb4eth0'
        uci set luci_statistics.collectd_exec.enable='1'
        uci commit luci_statistics; /etc/init.d/luci_statistics restart

## Backup uplinks

When wan stops reaching the internet, mwan3 moves traffic to the first backup uplink that is online and moves it back when wan recovers. It checks each uplink by pinging 1.1.1.1, 8.8.8.8 and 9.9.9.9 until two answer: every 5 seconds on wan, and every 30 seconds on a healthy backup to save mobile data (about 30 MB a month per backup). A backup that fails a check, or is coming up, is checked every 5 seconds. Every uplink starts offline (`initial_state 'offline'`, also added to an existing `/etc/config/mwan3` on sysupgrade by [`92-mwan3-initial-state`](files/etc/uci-defaults/92-mwan3-initial-state)) and is marked online only after 3 good checks in a row, so a replugged wan carries traffic again about 10-15 s after the link comes up, and a link that has DHCP but no internet never gets traffic. Each time wan goes offline or comes back, the router clears its connection table (`flush_conntrack`), so open connections reconnect straight away over the uplink now in use instead of hanging on the old one. A video call or download in progress restarts once at that moment. Status -> MultiWAN Manager in LuCI shows which uplink is in use. More on USB uplinks in the OpenWrt wiki: [smartphone USB tethering](https://openwrt.org/docs/guide-user/network/wan/smartphone.usb.tethering) and [WWAN](https://openwrt.org/docs/guide-user/network/wan/wwan/start).

| Uplink | Device | What to plug in | Setup |
| --- | --- | --- | --- |
| `wanusb` | usb0 | Android phone | Connect it by USB and turn on USB tethering |
| `wanusbeth` | eth2 | iPhone, a USB Ethernet adapter, or an LTE stick in HiLink/router mode | iPhone: turn on Personal Hotspot, connect by USB, unlock it and tap **Trust**. `usbmuxd` pairs it and the pairing is kept across reboots and sysupgrades. Adapters and HiLink sticks need nothing |
| `wwan` | wwan0 | LTE modem in QMI or MBIM mode | Auto-detected. An MBIM modem always needs an APN (`umbim` fails with `NO_APN` while `network.wwan.apn` is empty); QMI may work without one. For the APN, or if the SIM has a PIN, run `uci set network.wwan.apn='your.apn'` (and `network.wwan.pincode`), then `uci commit network; ifup wwan`. LuCI shows the `wwan` protocol as unsupported, but you can switch the interface to the QMI or MBIM protocol there and fill in the APN |

eth2 is the next free Ethernet name. If you plug in more than one USB Ethernet device, only the one that comes up as eth2 is used as a backup uplink. See the [QMI/MBIM dongle guide](https://openwrt.org/docs/guide-user/network/wan/wwan/ltedongle) for modems that start in USB storage mode (`usb-modeswitch` is included).

## USB storage

[`20-automount`](files/etc/hotplug.d/block/20-automount) mounts drives as soon as they appear, including drives that are already connected at boot:

| Drive | Mount point |
| --- | --- |
| USB drive (each partition) with a filesystem label | `/mnt/<label>`, for example `/mnt/Backup` or `/mnt/My_Photos` |
| USB drive with no label but a GPT partition name | `/mnt/<partition name>` |
| USB drive with neither | `/mnt/usb0`, `/mnt/usb1`, ... in the order they are plugged in; further partitions on the same drive at `/mnt/usb0-2`, ... |

Supported filesystems are ext2/3/4, f2fs, FAT, exFAT and NTFS. They are mounted with `noatime,nosuid,nodev`: setuid files and device nodes on a drive do nothing, while scripts and programs on it still run. Anything else, including an empty or unformatted drive, is left alone, and so is the eMMC.

- **Give your USB drives a label.** A label travels with the drive, so it gets the same path every time, in the board's USB 2.0 Type-A port (or a hub) and whatever else is plugged in. Set the label when formatting the drive on a PC, or rename the drive in the PC's file manager. Characters other than letters, digits, `.`, `_` and `-` become `_` (`My Photos` is mounted at `/mnt/My_Photos`). If two drives share a label, the second one gets `-2` (`/mnt/Backup-2`).
- **Unlabelled drives follow plug-in order.** Without a label or partition name, the same stick can be `usb0` today and `usb1` after a reboot. That is fine for copying files. For anything that depends on the path, label the drive, or add a mount point by UUID in LuCI (System -> Mount Points). A drive with an enabled mount point there is mounted by OpenWrt's `block-mount` instead and left alone here, so that is also the place for per-drive options such as `ro`, `uid`/`gid` or `umask`.
- **Unmount before unplugging** to avoid losing data: `umount /mnt/Backup`, or the Unmount button in System -> Mount Points.
- `logread | grep automount` shows what was mounted or skipped.

## eMMC wear

The image keeps routine writes to the eMMC low: system logs and statistics graphs stay in RAM, vnstat saves hourly (its maximum), nlbwmon saves every 12 hours, and there is no swap, Docker or DNS query log. To keep it that way:

- **Put heavy writers on a USB drive,** using its `/mnt/<label>` path (see [USB storage](#usb-storage)): downloads, file shares, packet captures (`tcpdump -w /mnt/Backup/x.pcap`) and saved graphs (Statistics -> Setup, data directory of the RRDTool plugin). If the drive is missing, that path is on the eMMC, so check that it is mounted first.
- **Do not add swap, Docker or DNS query logging** on the eMMC.

Check the wear over SSH:

    # life used: 0x01 is 0-10%, 0x02 is 10-20%, ...; pre_eol_info should be 0x01 (normal)
    cat /sys/block/mmcblk0/device/life_time /sys/block/mmcblk0/device/pre_eol_info
    # MB written to the overlay since boot
    awk '$3=="loop0"{print $10*512/1000000 " MB"}' /proc/diskstats

Do not read this from `mmcblk0`: the kernel also counts discarded (erased) space as writes there, about 31 GB when the first boot formats the overlay.

## Tailscale

Tailscale is installed but does not run until you set it up, so it costs nothing for those who do not use it.

1. In LuCI, go to System -> Startup, then Enable and Start `tailscale`. Or over SSH, run `/etc/init.d/tailscale enable && /etc/init.d/tailscale start`.
2. Over SSH, run this and open the login link it prints:

        tailscale up --accept-dns=false --advertise-routes=10.0.1.0/24 --advertise-exit-node

3. In the [Tailscale admin console](https://login.tailscale.com/admin/machines), open the router's **Edit route settings** and approve the `10.0.1.0/24` route, plus the exit node if you want one. Also consider **Disable key expiry** for the router, or remote access stops when its key expires.

From any device on your tailnet you can then open:

| What | How |
| --- | --- |
| LuCI | `https://100.x.y.z`, the router's Tailscale address (`tailscale ip -4` shows it) |
| SSH | the same address, once SSH is turned on (see [After installing](#after-installing)) |
| Devices on the lan | their normal `10.0.1.x` addresses. Linux clients need `tailscale up --accept-routes` |
| The internet through this router | pick the router as exit node in the Tailscale app |

Devices on the lan keep using LuCI at `https://10.0.1.1`, whether Tailscale is connected or not. Without Tailscale this is a normal router; connecting it only adds access.

Devices on the lan can also reach the tailnet by its `100.x.y.z` addresses. The remote device must not itself be on a network that uses `10.0.1.x`.

[`90-router-defaults`](files/etc/uci-defaults/90-router-defaults) sets this up with a `tailscale` firewall zone that accepts everything, so **every device and user on your tailnet gets this access**. Set a strong root password, and limit who can connect with [Tailscale's access controls](https://tailscale.com/kb/1018/acls) if you share the tailnet.

[`95-tailscale-autostart`](files/etc/uci-defaults/95-tailscale-autostart) runs on first boot and again after every sysupgrade. It keeps Tailscale enabled once its state file (`tailscale.settings.state_file`) exists, as the file is kept across sysupgrades, and off otherwise. Whether Tailscale is enabled is not itself kept, so to keep it off after a sysupgrade, also delete the state file.

mwan3 would otherwise send the router's replies to tailnet peers out the wan, so a phone that uses the router as its Tailscale DNS server or exit node gets no answers. [`91-tailscale-routing`](files/etc/uci-defaults/91-tailscale-routing) adds two routing rules (`network.tailscale_rt` and `tailscale_rt6`, priority 900, ahead of mwan3's rules) that look up Tailscale's table 52 for 100.64.0.0/10 and fd7a:115c:a1e0::/48. They are added on first boot and on every sysupgrade, but only if missing. To remove them: `uci delete network.tailscale_rt; uci delete network.tailscale_rt6; uci commit network; /etc/init.d/network reload`. The next sysupgrade adds them back.

Tailscale runs in iptables firewall mode (`tailscale.settings.fw_mode='iptables'`, set by [`90-router-defaults`](files/etc/uci-defaults/90-router-defaults)). In its default nftables mode it adds native nft rules to the `ip mangle` table that mwan3 manages through iptables. iptables can then no longer read that table, so every later mwan3 event fails with `iptables-restore: ... Chain already exists` and a failover can no longer switch uplinks. `mwan3 status` showing `table 'mangle' is incompatible` is the sign. iptables mode needs `kmod-ipt-nat` (for `MASQUERADE`), which the image includes. On a box set up from an older image, stop Tailscale *before* changing the mode, so that it removes its nftables rules while still in that mode:

    apk add kmod-ipt-nat
    /etc/init.d/tailscale stop
    uci set tailscale.settings.fw_mode='iptables'; uci commit tailscale
    /etc/init.d/tailscale start; /etc/init.d/mwan3 restart

If `logread | grep tailscaled` then shows `RULE_APPEND failed` and `ip route show table 52` is empty, nftables mode left its tables behind: stop Tailscale, check with `nft list table ip nat` (and `ip filter`, `ip6 nat`, `ip6 filter`) that they hold only `ts-*` chains, delete them with `nft delete table ip nat` and so on, and start it again.

dnsmasq answers tailnet peers as well (`localservice '0'`), so the router can be their DNS server; the firewall still blocks DNS from the wan.

A box set up from an older image keeps its settings, so there use **Auto Configure Firewall** on LuCI's Tailscale page (Services). For an exit node also allow forwarding from the `tailscale` zone to wan, and for DNS run `uci set dhcp.@dnsmasq[0].localservice='0'; uci commit dhcp; /etc/init.d/dnsmasq restart`.

## Fan and RTC

Settings in this section go in `/boot/config.txt`, which lives on the boot partition rather than the overlay. So a factory reset keeps them, and a sysupgrade with keep settings carries them over. A fresh flash or `sysupgrade -n` replaces `config.txt` with the image's. To make a setting part of the image, add the line to the `for line in ...` list in [`build.sh`](build.sh) that appends to `config.txt`.

### Fan on the 4-pin header

The fan header is on by default (`dtoverlay=pwm-gpio-fan,fan_gpio=19` with the `pwm-fan` driver). The CM4-DUAL-ETH-MINI wires the fan's PWM input to GPIO19 and its tachometer (FG) input to GPIO17; the overlay drives GPIO19 with four temperature-based cooling states. Without a fan connected, this does nothing.

1. Connect a 5V PWM fan and boot. It spins up with the CPU temperature and stays off while the CPU is cool.
2. Check that it is registered: `cat /sys/class/thermal/cooling_device*/type` lists `pwm-fan`, and `cat /sys/class/hwmon/hwmon*/pwm1` shows its current speed (0-255).
3. Optionally tune when it spins up with `fan_temp0` ... `fan_temp3`, plus the matching `fan_temp0_hyst` ... `fan_temp3_hyst` and `fan_temp0_speed` ... `fan_temp3_speed` parameters (temperatures in millidegrees Celsius, speeds 0-255) on the `dtoverlay=pwm-gpio-fan,...` line. See the [config.txt documentation](https://www.raspberrypi.com/documentation/computers/config_txt.html).

### RTC

The CM4 has no built-in real-time clock, and the CM4-DUAL-ETH-MINI has no RTC, so at boot OpenWrt sets the clock to the date of the newest file in `/etc`, and it stays behind until NTP corrects it once an uplink is up. [`20-rtc`](files/etc/hotplug.d/ntp/20-rtc) is kept and only runs if `/dev/rtc0` exists, so it is harmless here. If an RTC is added another way, the hook saves the time whenever ntpd gains or changes sync (the `stratum` hotplug event), not on every time update, so the clock is right after a power cut too.

## Updating

- **Latest packages, same release:** run `./build.sh` again. The Image Builder reads the release's online package indexes on every build. Kernel modules change only with a new release.
- **New release:** pick the version from [OpenWrt releases](https://downloads.openwrt.org/releases/) and run `./build.sh <version>`. Before installing, check:
  - `rpi-4` is still a profile: `make -C imagebuilder-<version>-bcm2711 info`.
  - `imagebuilder-<version>-bcm2711/target/linux/bcm27xx/image/config.txt` exists.
  - `80_mount_root` (see [preinit and root mount](https://openwrt.org/docs/techref/preinit_mount)) and the "Partition layout has changed" full-image write still exist in the release's `base-files`.
  - If apk cannot select a package, the package was renamed; update the list.
  - If the build stops because `sha256sums` is not signed by a key in `keys/`, OpenWrt has moved to a new signing key. Look up the new key on [OpenWrt's signatures page](https://openwrt.org/docs/guide-user/security/signatures), download it from [openwrt/keyring](https://github.com/openwrt/keyring) (`gpg/<key id>.asc`), and check its fingerprint against that page with `gpg --show-keys`. Then add it to `keys/`.
  - The release notes mention no config migrations you need to handle.
- **Roll out:** build with `./build.sh --release <version>`, then on the box run `sysupgrade -T`, then sysupgrade. Run the checks above and test the failover by unplugging eth0. If anything fails, delete the new release folder and roll back.
- **Avoid:** Attended Sysupgrade, which installs a stock image without the grow hook or the defaults. Also avoid upgrading every package with `apk upgrade` on the box: the overlay fills with duplicate copies, and kernel modules can stop matching the kernel.

## Save a release

    ./build.sh --release [version]

After a successful build, this creates `releases/YYYY-MM-DD-HHMM/`. The folder name uses the local time to the minute, so several builds on the same day never collide. An existing folder is never overwritten. The folder contains:

| File | Contents |
| --- | --- |
| `*-squashfs-factory.img.gz`, `*-squashfs-sysupgrade.img.gz` | The images |
| `*.manifest` | Package list; the file names carry the OpenWrt version |
| `sha256sums` | Checksums, verified after copying |
| `build-inputs/` | `build.sh`, `files/`, `keys/` and `README.md` exactly as used for the build |

The release is saved before it has been tested on the box. If testing fails, delete that folder.

To rebuild an old release, copy its `build-inputs/*` back into this folder, then run `./build.sh <its version>`.

## Recovery

- **Factory reset:** in LuCI, System -> Backup / Flash Firmware -> Perform reset. Or run `firstboot -y && reboot`. See [failsafe mode and factory reset](https://openwrt.org/docs/guide-user/troubleshooting/failsafe_and_factory_reset).
- **Roll back:** sysupgrade the previous release's image with `-n`, or reflash its factory image.
- **Restore an eMMC backup:** expose the eMMC with `rpiboot` (steps 2 and 3 of [Fresh flash over USB](#fresh-flash-over-usb-erases-the-emmc)), then run `zstd -dc emmc-backup.img.zst | sudo dd of=/dev/sdX bs=4M conv=fsync status=progress`.
- **Boot stops at "Waiting for root device PARTUUID=...":** the MBR disk ID does not match `cmdline.txt`. This can happen after repartitioning the eMMC with other tools. Expose the eMMC with `rpiboot` as above, then run `sudo sfdisk --disk-id /dev/sdX 0x<id from partuuid.txt>`. `partuuid.txt` is on the boot partition.

## License

The contents of this repository (`build.sh`, `files/` and the documentation) are licensed under the [GNU General Public License v2.0 only](LICENSE) (`SPDX-License-Identifier: GPL-2.0-only`), the same license as the OpenWrt core they plug into. The OpenWrt public key in [`keys/`](keys) is published by OpenWrt in [openwrt/keyring](https://github.com/openwrt/keyring) and is included unchanged, so that the release checksums can be verified.

The images that `build.sh` produces are made of OpenWrt and its packages, which keep their own licenses, most of them GPL. If you publish those images, also make the matching source available. For an Image Builder build, that is the OpenWrt release you built from (for example [25.12.7](https://downloads.openwrt.org/releases/25.12.7/)) and its package feeds.

## References

- [Waveshare CM4-DUAL-ETH-MINI wiki](https://www.waveshare.com/wiki/CM4-DUAL-ETH-MINI) and [product page](https://www.waveshare.com/cm4-dual-eth-mini.htm)
- [OpenWrt Image Builder](https://openwrt.org/docs/guide-user/additional-software/imagebuilder)
- [OpenWrt bcm27xx target](https://openwrt.org/docs/techref/targets/bcm27xx) and [25.12.7 downloads](https://downloads.openwrt.org/releases/25.12.7/targets/bcm27xx/bcm2711/)
- [mwan3 multi-WAN](https://openwrt.org/docs/guide-user/network/wan/multiwan/mwan3)
- [Smartphone USB tethering](https://openwrt.org/docs/guide-user/network/wan/smartphone.usb.tethering), [WWAN](https://openwrt.org/docs/guide-user/network/wan/wwan/start) and [QMI/MBIM dongles](https://openwrt.org/docs/guide-user/network/wan/wwan/ltedongle)
- [SQM (Smart Queue Management)](https://openwrt.org/docs/guide-user/network/traffic-shaping/sqm)
- [OpenWrt signing keys](https://openwrt.org/docs/guide-user/security/signatures) and [openwrt/keyring](https://github.com/openwrt/keyring)
- [uci-defaults](https://openwrt.org/docs/guide-developer/uci-defaults)
- [sysupgrade](https://openwrt.org/docs/guide-user/installation/sysupgrade.cli)
- [Failsafe mode and factory reset](https://openwrt.org/docs/guide-user/troubleshooting/failsafe_and_factory_reset)
- [raspberrypi/usbboot (rpiboot)](https://github.com/raspberrypi/usbboot)
- [Raspberry Pi config.txt](https://www.raspberrypi.com/documentation/computers/config_txt.html)
