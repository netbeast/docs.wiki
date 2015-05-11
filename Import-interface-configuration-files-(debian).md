We divided `/etc/network/interfaces` so it imports a configuration folder, making it more flexible to store individual interfaces configuration:

```
# At /etc/network/interfaces
auto lo eth0 wlan0 wlan1

iface lo inet loopback
iface eth0 inet dhcp

source /etc/network/interfaces.d/*
```

and the individual configuration would be:
```
# at /etc/network/interfaces.d/wlan0
iface wlan0 inet manual
wpa-roam /etc/wpa_supplicant/wpa_supplicant.conf
```

<p>Any doubt reach us at @netbeast_co (twitter) or staff [at] netbeast.co.</p>
<p>Written with ♥, by Pablo Pizarro</p>