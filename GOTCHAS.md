# Gotchas

- **Pairing without bonding.** No persistent BlueZ agent runs on this system, so BlueZ leaves the adapter `Pairable: no` (kernel setting `bondable` off). Pairing still succeeds, but the kernel drops the link key and the device shows `Paired: yes, Bonded: no`, then needs several tries to reconnect. The pair flow therefore runs `bluetoothctl pairable on` first (BT-14). Check with `btmgmt info`: `current settings` must include `bondable`.
