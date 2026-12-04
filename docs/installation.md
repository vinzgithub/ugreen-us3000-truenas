# Installation guide — UGREEN US3000 on TrueNAS SCALE

[Français](installation.fr.md) · [Home](../README.md)

## 1. Before you start

I tested this approach on a DXP4800 Plus with TrueNAS 25.10.8. The built-in NUT monitor was 2.8.0; the container ran NUT 2.8.5 with the Arduino HID subdriver. This is a community workaround, not a supported installer.

Back up the TrueNAS configuration and important data. Arrange physical access, a maintenance window and a way to restore mains power immediately. Do not disconnect the UPS DC output or USB cable to simulate a mains failure. Do not proceed if the NAS already has an unhealthy pool or a depleted battery.

The idea is simple: the container talks to the UPS over USB; TrueNAS talks to the container over the local loopback interface and remains responsible for shutting down the NAS. Only one USB driver should claim the UPS.

## 2. Identify the UPS and prepare private storage

Connect the USB data cable and open the TrueNAS shell. Run:

```sh
lsusb
```

Look for vendor/product ID 2b89:ffff. If absent, check the cable and USB port first. Note the bus/device number; it can change after a reboot.

Create a private dataset using the TrueNAS UI, then two directories called nut and control under it. The paths in this guide are examples: replace `<POOL>` and `<PRIVATE_DATASET>` with your own values before executing anything. Never share these directories over SMB/NFS. Keep the control directory root-owned and mode 700; its scripts mode 700 and its password file mode 600.

## 3. Prepare the NUT container

Download the examples from [config](../config/). Remove the .example suffix when deploying them. The ups.conf driver settings are those tested. The Compose file reproduces the inspected container settings with anonymized paths; it is not a full app export.

The image actually used in the tests was confirmed with docker inspect:

```text
ghcr.io/j-u-n-o/nut-upsd@sha256:1585dffde704770400fa8237d3ed0bc2630d9483653e18fb000c6ab1d55b495d
```

This digest pins the image content. USB is passed directly to the container with rw permissions; substitute your own bus and device numbers. The inspected container uses `docker-entrypoint.sh`, no additional command or explicit user override, a standard app network, `unless-stopped`, no privileged mode, a loopback-only port and a read-only `/etc/nut` mount. Image environment variables were not audited; consult the [image project](https://github.com/J-u-n-o/nut-upsd) and validate the template on your installation.

Replace all placeholders in compose.yaml and upsd.users. Use two different strong random passwords. Keep upsd.users readable only by the necessary service account. If the image cannot use a read-only configuration mount, review its requirements before changing permissions. Avoid privileged mode when a restricted USB mapping works.

In Apps > Discover Apps, open the three-dot menu and select **Install via YAML**. Give the app a name (for example `nut-us3000`), paste the adapted Compose example, review and install. See the [TrueNAS custom app documentation](https://www.truenas.com/docs/scale/25.10/scaleuireference/apps/installcustomappscreens/). Do not install packages directly into the TrueNAS appliance OS. Disable any competing USB NUT driver before starting the container; maintain power protection while changing the configuration.

Publish TCP 3493 only on 127.0.0.1. The wildcard LISTEN in the container is not a request to expose the service on your LAN. Verify on the host:

```sh
ss -ltn | grep ':3493'
upsc us3000ups@127.0.0.1
upscmd -l us3000ups@127.0.0.1
```

Expected: a local listener, battery.charge, ups.status, battery.charge.low = 35 and shutdown.return in the supported command list. Check the actual driver version in container logs. Do not send the shutdown command yet. If the device is missing, inspect logs, USB access and the image's driver version. A static USB mapping must be checked after reboot.

## 4. Configure the native TrueNAS UPS service

In the TrueNAS UI, open System Settings > Services > UPS (labels may differ by release). Select secondary/slave mode. Set:

| Setting | Value |
|---|---|
| Identifier | us3000ups |
| Remote host | 127.0.0.1 |
| Remote port | 3493 |
| Monitor user | monitor |
| Monitor password | Your monitor password |
| Shutdown mode | UPS goes on battery |
| Shutdown timer | 1800 seconds |
| Power down UPS | Disabled when using the custom script |

Save and start the service; enable automatic startup. Start with the normal TrueNAS shutdown command until monitoring is verified. The final tested setup used a custom shutdown command, described below. Check:

```sh
systemctl is-active nut-monitor
midclt call ups.config | jq '{mode,identifier,remotehost,remoteport,shutdown,shutdowntimer,powerdown}'
journalctl -u nut-monitor -n 30 --no-pager
```

Expected: active monitor and communication established. Avoid publishing full API output, which can include secrets. If authentication fails, check that the monitor username/password and secondary role match the server.

## 5. Understand the battery policy

1800 seconds is a continuous on-battery timer; mains recovery cancels it. The driver uses ignorelb and override.battery.charge.low = 35 to derive low battery from the reported charge. This replaces the hardware low-battery signal, so first confirm the charge reading is reliable. The threshold is strictly below 35%, not a guaranteed reserve. The monitor may take additional time to initiate shutdown. These numbers are my choices, not manufacturer guidance. A shorter timer or higher threshold may suit a different load.

OL means mains online; OB means on battery; LB means low battery. My UPS reported OL DISCHRG CHRG on mains, so I did not treat DISCHRG alone as a power failure.

## 6. Optional: automatic power recovery

Read [scripts](../scripts/) before installing anything. The examples are adaptations, not a one-click installer. Copy shutdown.sh.example to your private control directory as shutdown.sh, replace DIR, check executable paths, and create the password file securely with the dedicated shutdown account password. Do not put that password in shell history or Git. The account is restricted to shutdown.return.

For a concrete example, first adapt the following shell variable (the path is illustrative):

```sh
CONTROL='/mnt/<POOL>/<PRIVATE_DATASET>/control'
# Replace placeholders before running the following commands.
# Copy the downloaded .example files into CONTROL without the suffix first.
chown root:root "$CONTROL" "$CONTROL"/*.sh
chmod 700 "$CONTROL" "$CONTROL"/*.sh
# Create the password file with a private editor; do not paste it in a command.
chown root:root "$CONTROL/password"
chmod 600 "$CONTROL/password"
sh -n "$CONTROL/shutdown.sh"
"$CONTROL/shutdown.sh" --check
```

Run the checks as root. This checks status, delays and advertised command support; it does not prove that the power-off command works. The command --shutdown IS destructive: it can turn off the NAS and UPS output.

The tested shutdown hook requests shutdown.return only when OB is present and OL absent, then powers off the NAS even if the request fails. With mains present it skips the UPS output cut. The 180-second offdelay must exceed the actual time needed to stop the NAS safely. Do not enable this hook until that is established. An accepted command does not prove the physical output was cut.

Use the supported TrueNAS UPS configuration to set the shutdown command to your absolute path followed by --shutdown. If your version does not expose that setting, consult its API documentation instead of editing generated NUT files. Check the BIOS power-loss setting (Power On on my NAS).

The optional RTC wrapper schedules a wake-up after 600 seconds, with a marker intended to prevent repeated wake-ups. The recovery script is based on the original tested file, with anonymized paths and an additional placeholder guard. Test RTC behavior separately, including mains return and boot while on battery. To reproduce the RTC configuration, copy all three scripts without the `.example` suffix, adapt `DIR` in each, and apply the permissions above. In **System > Advanced Settings > Cron Jobs > Add**, set the command to `/mnt/<POOL>/<PRIVATE_DATASET>/control/rtc-recovery.sh` (replace placeholders), user `root`, custom schedule `* * * * *` (every minute), and Enabled. Save. See [Managing Cron Jobs](https://www.truenas.com/docs/scale/25.10/scaletutorials/systemsettings/advanced/managecronjobsscale/). Verify the job exists using the read-only command below:

```sh
midclt call cronjob.query | jq '.[] | select(.command | contains("rtc-recovery.sh")) | {user, schedule, enabled}'
```

Expected: root, five `*` schedule fields, enabled true. After checking `shutdown-rtc.sh --check`, set the UPS shutdown command to the absolute path of `shutdown-rtc.sh` followed by `--shutdown`, instead of `shutdown.sh --shutdown`. The setting is documented in the [UPS service reference](https://www.truenas.com/docs/scale/25.10/scaleuireference/systemsettings/services/upsservicesscreenscale/). The recovery job only removes the marker after a different boot with mains online; it does not wake the machine itself. Do not use the example on a production NAS without testing; disabling an RTC alarm can interfere with other scheduled wake-ups.

## 7. Validate one step at a time

See [test procedure and results](testing.md). Begin with a short mains interruption and verify that OL returns and the timer is cancelled. Only then attempt a full shutdown under supervision. Keep a working fallback and do not leave the NAS unattended during initial tests.

## 8. Maintenance and rollback

After a TrueNAS or container update, verify USB mapping, driver version, monitor connection, startup order and shutdown configuration. Review journal messages locally. If reverting, restore a supported shutdown command before removing the custom scripts or disabling the NUT container; restore a compatible UPS monitoring solution promptly. Never leave a NAS relying on a removed script. Disable any custom recovery job and clear its RTC alarm only if you own that alarm.

The tested setup stores its app configuration and scripts on a data pool: if that pool is unavailable the custom shutdown hook may be unavailable too. A supported fallback outside that pool is still needed. Repeated outages, exact electrical delays and RTC wake source are not fully validated.
