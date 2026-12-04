# UGREEN US3000 UPS on TrueNAS SCALE

[Version française](README.fr.md)

I use a UGREEN DXP4800 Plus running TrueNAS. I wanted my US3000 UPS to keep the NAS running through short power cuts, shut it down safely during a longer outage, and allow it to restart when power returned.

After receiving useful information from UGREEN support, I tested a solution combining a newer NUT container with the native TrueNAS UPS monitor. I am sharing what worked for me so that other users can build on it.

## Start here

1. [Installation, step by step](docs/installation.md) — prerequisites, USB detection, container, TrueNAS settings and optional recovery.
2. [Testing and troubleshooting](docs/testing.md) — what to check before disconnecting mains, expected results and my actual test.
3. [Configuration examples](config/) — replace the placeholders before deploying.
4. [Shutdown and recovery scripts](scripts/) — optional examples; read the guide before enabling them.

## Tested environment

| Component | Version/model |
|---|---|
| NAS | UGREEN DXP4800 Plus |
| UPS | UGREEN US3000 |
| TrueNAS | 25.10.8 |
| Container NUT | 2.8.5, usbhid-ups / Arduino |
| Native UPS monitor | NUT 2.8.0, secondary mode |

```mermaid
flowchart LR
  A[US3000 UPS] -->|USB| B[NUT container]
  B -->|Local NUT connection| C[TrueNAS UPS monitor]
  C --> D[Graceful NAS shutdown]
  D --> E[Optional UPS output and RTC recovery]
```

My policy is a 30-minute continuous battery timer or earlier shutdown when reported charge falls below 35%. In the final test on 4 December 2026, shutdown began after 28 minutes 51 seconds at 33%, the UPS command was accepted, the NAS restarted after mains returned and all ZFS pools were healthy.

## Read before installing

This is an independent community workaround. The driver settings and observed behavior are documented from my actual setup. The three scripts are based on the original tested files, with anonymized paths and an added placeholder guard. The Compose template reflects inspected container settings, including the pinned image and restricted USB access; environment settings were not audited, and deployment on a fresh NAS has not been tested. The exact electrical delays, restart source and repeated outages remain to be verified. No personal network details or real credentials are included.

## Thanks

Thanks to UGREEN support, the Network UPS Tools developers and the TrueNAS community.

- [J-u-n-o/nut-upsd — container image project](https://github.com/J-u-n-o/nut-upsd)
- [Network UPS Tools](https://networkupstools.org/)
- [TrueNAS documentation](https://www.truenas.com/docs/)

Original project content: MIT license. Third-party software retains its own licenses.
