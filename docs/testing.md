# Testing the UPS

[Français](testing.fr.md) · [Installation](installation.md)

## Before touching the mains

Back up your data, check pool health, charge the UPS fully and arrange physical access. Stop unnecessary workloads. Only disconnect the mains input to the UPS; never pull the NAS power output to test a graceful shutdown. Do not run shutdown.return as a discovery command.

## Test 1 — Short outage

Open two shells and run:
```sh
watch -n 5 'upsc us3000ups@127.0.0.1 ups.status; upsc us3000ups@127.0.0.1 battery.charge'
```
```sh
journalctl -fu nut-monitor
```
Disconnect the UPS mains input briefly. Expect OB and a shutdown timer. Restore mains well before either shutdown threshold. Expect OL and cancellation of the timer. If not, stop and investigate before continuing. DISCHRG alone is not proof of an outage.

## Test 2 — Full shutdown

With a fully charged battery and a healthy NAS, repeat the outage while supervised. Observe the reported charge and time. The configured timer is 1800 seconds, and the alternative trigger is OB + LB when charge drops below 35%. Neither guarantees a fixed minimum reserve. Restore mains immediately if charge drops unexpectedly fast or the NAS fails to initiate shutdown. Do not deliberately exhaust the battery.

If using the custom hook, verify the OS finishes shutting down before the UPS cuts output. If it does not, stop using that hook and review the delay. After shutdown, restore mains and observe whether the NAS restarts; be ready to start it manually. Check:
```sh
systemctl is-active nut-monitor
upsc us3000ups@127.0.0.1 ups.status
zpool status -x
```

## Actual results — 4 December 2026

| Event | Observed |
|---|---|
| Start of final outage | 100% |
| Charge just before LB | 35% |
| LB reported | 33% |
| Shutdown initiated | 28 min 51 s after outage |
| RTC alarm | Scheduled for 600 s |
| shutdown.return | Accepted |
| UPS indicator | Went out |
| NAS | Restarted after mains was restored |
| NUT monitor | Reconnected |
| ZFS | All pools are healthy |

The low-battery path triggered before the 30-minute timer expired. An earlier supervised test with a temporary 95% threshold also triggered shutdown. The final threshold was restored to 35%.

The precise cause of the final restart (RTC or power restoration), the physical output voltage, exact output delays, the full 30-minute timer shutdown path and repeated outages have not all been independently verified. Do not infer these from command acceptance alone.

## Troubleshooting

| Symptom | First check |
|---|---|
| No USB device | Data cable, lsusb, USB permissions |
| Driver fails | Actual NUT version and Arduino support |
| Connection refused | Container logs and loopback port |
| Authentication failed | Separate credentials and secondary role |
| OL DISCHRG CHRG | Check OL/OB rather than DISCHRG alone |
| NAS fails to restart | BIOS, power output, RTC, physical access |
| Pool unavailable | Custom script may also be unavailable |

Share only sanitized log excerpts. Never publish credentials, hostnames, raw audit logs or private network addresses.
