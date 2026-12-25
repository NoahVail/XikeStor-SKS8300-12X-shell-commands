# XikeStor SKS8300-12X — CLI quick reference

Firmware: `R0002 02/27/2026` · Verified 2026-12-25 on 1 unit (opposite TrueNAS CORE, LACP)
Recovered from the switch's own `?` output and a working session — not from any vendor
manual. Verify against your firmware before trusting.

## ⚠ The published manual is for a different switch

**SKS83 Series CLI Operation Manual V2.1** covers the **SKS8310-8X / SKS8300-8T**.
That image uses `system-view`, `channel-group`, `interface range`, `quit`.
The SKS8300-12X does **not**. If a guide tells you `channel-group`, it's the wrong switch.

## Modes

```
Switch>                          user EXEC (login)
enable                        -> Switch#                (works ONLY from '>')
config terminal               -> Switch(config)#
interface ethernet 0/0/N      -> (config-if-ethernet-0/0/N)#
interface eth-trunk N         -> (config-if-eth-trunk-N)#
interface vlan-interface N    -> (config-if-vlan-interface-N)#
exit = one level up   |   end = back to Switch#   |   quit = disconnect
```

## Naming

| Thing | Format | Example |
|---|---|---|
| Physical port | `0/0/<1-12>` | `0/0/2`, displayed `e0/0/2` |
| LAG | `eth-trunk <n>` | `interface eth-trunk 1` |
| SVI | `vlan-interface <n>` | `interface vlan-interface 1` |
| Negate | `undo` | there is no `no` |

## Show commands (all confirmed working)

| Purpose | Command |
|---|---|
| All ports | `display interface brief` |
| One port | `display interface ethernet 0/0/2` |
| Optics / DDM | `display interface transceiver 0/0/2` (listed by `?`, untested) |
| LAG state | `display lacp local` |
| LACP partner | `display lacp neighbor` |
| LACP system ID | `display lacp sys-id` |
| Running config | `display running-config` |
| Flash config | `display startup-config` |
| Help | `?` / `display ?` / `display interface ?` / `display lacp ?` |

`display interface` accepts only `brief`, `ethernet`, `transceiver`.
`display lacp` accepts only `local`, `neighbor`, `sys-id`.

## LAG = `eth-trunk` + `link-aggregation`

```
Switch>enable
Switch#config terminal
Switch(config)# link-aggregation load-balance src-dst-ip
Switch(config)# interface eth-trunk 1
Switch(config-if-eth-trunk-1)# link-aggregation mode dynamic
Switch(config-if-eth-trunk-1)# exit
Switch(config)# interface ethernet 0/0/2
Switch(config-if-ethernet-0/0/2)# link-aggregation eth-trunk 1
Switch(config-if-ethernet-0/0/2)# lacp mode active
Switch(config-if-ethernet-0/0/2)# exit
Switch(config)# interface ethernet 0/0/4
Switch(config-if-ethernet-0/0/4)# link-aggregation eth-trunk 1
Switch(config-if-ethernet-0/0/4)# lacp mode active
Switch(config-if-ethernet-0/0/4)# exit
Switch(config)# end
Switch# copy running-config startup-config
Switch# display startup-config
```

- Success is **silent** — only errors print.
- Adding a port warns: `Remember to re-config mac-addresses associated with port e0/0/N` (informational).
- `lacp ?` in port mode offers `mode active|passive`, `period short|long`, `port-priority`.
- `lacp mode active` is accepted but may not appear in the config dump — check Actor-state bit 1 instead.

## Save — `copy` is the verb

```
copy running-config startup-config     (y/n) -> "Update startup config successfully."
copy startup-config running-config     reverse direction, untested
```

Not on this image: `write`, `save`, `save current-config`, `display current-configuration`.

## Same job in the web UI (English)

`Home / Network / Link / LACP Configuration` — System Priority, Load-balance Mode,
Group ID, Eth-trunk Mode, and a table of groups with Enable port / Sync port /
Aggregate ID. `Aggregate ID` is the same number as `Logic-port` in `display lacp local`.
Per-port `lacp mode/period/port-priority` are CLI-only.

## Dead ends

| You might try | Use instead |
|---|---|
| `show ...` | `display ...` |
| `display interface ethernet status` | `display interface brief` |
| `display eth-trunk 1` | `display lacp local` |
| `display lacp brief`, bare `display lacp` | `display lacp local` / `neighbor` / `sys-id` |
| `display current-config` / `…-configuration` | `display running-config` |
| `link-aggregation mode lacp` | `link-aggregation mode dynamic` |
| `channel-group`, `system-view`, `interface range`, `1/0/1` | other model's manual |

## Expected LACP output

```
# no partner yet (island) — this is NORMAL before the other end is configured
State No-bndl   Actor-state 10111111   neighbor ID 32768,000000000000   nei-state 00010000

# partner negotiating
State bndl      Actor-state 10111100   neighbor ID 32768,<partner MAC>  nei-state 10111100
```

Actor-state bit order: `activity/timeout/aggregation/synchronization/collecting/distributing/defaulted/expired`
— so `10111111` = everything good except `defaulted` and `expired` (no real partner),
and `10111100` = real partner, fully bundled.

## Method that produced this sheet

Run `?` at every prompt plus `display ?`, `display interface ?`, `display lacp ?` and paste the
output. The box documents itself; the manual does not.
