# XikeStor-SKS8300-12X-shell-commands
Select commands for XikeStor SKS8300 switch in English because the manual is in Chinese.

Kagi's AI assistant helped me set up LAGG bonding on this switch (opposite a TrueNAS Core box).

Same assistant prepped this guide. I don't know if it's all useful and I'm iffy on the layout. 

# XikeStor SKS8300-12X — CLI quick reference
Firmware: <R0002 02/27/2026>   |  Verified: <12/25/2026e>, 1 unit
Not from any vendor manual — recovered from the switch's own `?` output +
working session. Verify against your firmware before trusting.

## Warning: the published manual is for a different switch
SKS83 Series CLI Operation Manual V2.1 covers SKS8310-8X / SKS8300-8T.
That image uses: system-view, channel-group, interface range, quit.
This 12X does NOT. If a guide tells you `channel-group`, it's the wrong one.

## Modes
  Switch>              user EXEC (login)
  enable               -> Switch#        (works ONLY from '>')
  config terminal      -> Switch(config)#
  interface ethernet 0/0/N                -> (config-if-ethernet-0/0/N)#
  interface eth-trunk N                   -> (config-if-eth-trunk-N)#
  interface vlan-interface N              -> (config-if-vlan-interface-N)#
  exit = one level up | end = back to Switch# | quit = disconnect

## Naming
  port: 0/0/1 .. 0/0/12   (displayed e0/0/N)
  LAG:  eth-trunk 1-52
  SVI:  vlan-interface 1
  negative = undo         (there is no 'no')

## Show (all confirmed)
  display interface brief                  all ports: link, f10G-f10G, PVID, mode, VLAN
  display interface ethernet 0/0/2         link state, actual speed, 10GBASE-R, counters
  display interface transceiver 0/0/2      DDM  (listed by ?, untested)
  display lacp local                       trunk mode, member State (bndl/No-bndl),
                                           A-Key/O-Key, Actor-state, hash policy
  display lacp neighbor                    partner ID / Timeout / Nei-state
  display lacp sys-id
  display running-config                   live config
  display startup-config                   FLASH config - the persistence proof
  display ?                                ~90 further names (vlan, mac-address-table,
                                           lldp, version, utilization ...)
Only these under 'display interface': brief | ethernet | transceiver
Only these under 'display lacp':      local | neighbor | sys-id

## LAG = eth-trunk + link-aggregation (the whole job)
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

  * success is SILENT - only errors print
  * adding a port warns: "Remember to re-config mac-addresses
    associated with port e0/0/N"  (informational)
  * per-port lacp ?: mode active|passive | period short|long | port-priority
  * 'lacp mode active' is accepted but may not appear in the config dump -
    check Actor-state bit 1 instead

## Save
  copy running-config startup-config      (y/n) -> "Update startup config success."
  copy startup-config running-config       reverse, untested
  No: write, save, save current-config, enable-at-#

## Dead ends (don't waste time)
  show ...                          -> display ...
  display interface ethernet status -> use 'display interface brief'
  display eth-trunk 1               -> use 'display lacp local'
  display lacp brief / bare 'display lacp'
  display current-config / current-configuration -> display running-config
  channel-group / system-view / interface range / 1/0/1  (other manual)
  link-aggregation mode lacp        -> the keyword is 'dynamic'

## Expected LACP output (worked example)
  before partner:  State No-bndl  Actor-state 10111111
                   neighbor ID 32768,000000000000  nei-state 00010000
  after  partner:  State bndl     Actor-state 10111100
                   neighbor ID 32768,<partner MAC>  nei-state 10111100
  Actor-state bit order: activity/timeout/aggregation/synchronization/
                         collecting/distributing/defaulted/expired

## Method that produced this sheet
  Run `?` at EVERY prompt, `display ?`, `display interface ?`, `display lacp ?`
  and paste the output. The box documents itself; the manual does not.
