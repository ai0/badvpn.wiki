`ss-local -u -c /etc/shadowsocks.json -f /var/run/shadowsocks.pid`

`ip tuntap add dev tun6 mode tun`

`ip addr add 10.6.0.1/24 dev tun6`

#`ip link set dev tun6 mtu 1400`

`ip link set dev tun6 up`

`tun2socks --tundev tun6 --netif-ipaddr 10.6.0.2 --netif-netmask 255.255.255.0 --socks-server-addr 127.0.0.1:1080 --enable-udprelay`