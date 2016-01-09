> ip tuntap add dev tun6 mode tun

> ip addr add 10.6.0.1/24 dev tun6
ip link set dev tun6 mtu 1400
ip link set dev tun6 up

> `badvpn-tun2socks --tundev <tun_spec> --netif-ipaddr 10.0.0.1 --netif-netmask 255.255.255.0 --socks-server-addr 127.0.0.1:1080 --enable-udprelay`