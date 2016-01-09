> ip tuntap add dev tun0 mode tun


> badvpn-tun2socks --tundev <tun_spec> --netif-ipaddr 10.0.0.1 --netif-netmask 255.255.255.0 --socks-server-addr 127.0.0.1:1080 --enable-udprelay