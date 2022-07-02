# CLI way

Monitor interface can be created on any phy since Linux always supports monitor interface mode in software, regardless of driver features on a given WiFi NIC. To create a monitor mode interface `wlan0monitor0` on device `phy0`, use `iw phy phy0 interface add wlan0monitor0 type monitor`.