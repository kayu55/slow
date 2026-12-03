# slow
````
wget -q https://github.com/kayu55/slow/raw/main/slowdns-linux-amd64.tar.gz -O slowdns.tar.gz
ls -lh
````

````
tar -xvf slowdns.tar.gz
ls -lh
chmod +x slowdns* dnss* 2>/dev/null; chmod +x *
ls -lh
````

```
mkdir -p /root/slowdns
````

````
wget -O install.sh "raw.githubusercontent.com/kayu55/slow/main/install.sh" &&  chmod +x install.sh
````

````
wget -O slowdns "raw.githubusercontent.com/kayu55/slow/main/slowdns" &&  chmod +x slowdns
````
````
chmod +x /root/install.sh /root/slowdns; sudo bash /root/install.sh install
````

````
sudo bash /root/install.sh install
````
### Dalam
````
systemctl stop slowdns; killall slowdns; killall -9 slowdns; systemctl stop systemd-resolved; systemctl disable systemd-resolved; sed -i 's/#*DNSStubListener=.*/DNSStubListener=no/' /etc/systemd/resolved.conf; echo "nameserver 1.1.1.1" > /etc/resolv.conf; ss -tulpn | grep 53; printf "1\n\n\nns.jos.aryablitar-sgdo.com\n\n" | bash /root/install.sh
````

````
journalctl -u slowdns -f
````
## cek key
````
cat /root/server.pub; echo "---"; cat /root/slowdns.env
````
````
cat /root/slowdns/server.pub; echo "---"; cat /root/slowdns/slowdns.env
````
````
cat /root/server.pub; echo "---"; cat /root/slowdns.env
````
````
systemctl status slowdns
````
````
curl -4 -s ifconfig.me; echo; cat /root/ip
````
### jos
````
rm -f /etc/netplan/60-static.yaml; IFACE=$(ip route | grep default | awk '{print $5}' | head -n1); IP=$(ip -4 addr show $IFACE | grep -oP 'inet \K[0-9./]+' | head -n1); GW=$(ip route | grep default | awk '{print $3}' | head -n1); MAC=$(cat /sys/class/net/$IFACE/address); echo "IFACE: $IFACE | IP: $IP | GW: $GW | MAC: $MAC"; cat > /etc/netplan/60-static.yaml <<EOF
network:
  version: 2
  ethernets:
    $IFACE:
      dhcp4: false
      dhcp6: false
      match:
        macaddress: $MAC
      set-name: $IFACE
      addresses:
        - $IP
      routes:
        - to: default
          via: $GW
      nameservers:
        addresses: [8.8.8.8, 1.1.1.1]
EOF
chmod 600 /etc/netplan/60-static.yaml; cat /etc/netplan/60-static.yaml; netplan apply; echo "=== HASIL ==="; curl -4 -s ifconfig.me; echo; cat /root/ip
````

````
curl -4 -s ifconfig.me; echo; cat /root/ip
````

````
echo "TES icanhazip:"; curl -s --max-time 5 ipv4.icanhazip.com; echo " <- kosong kan?"; echo "TES ifconfig:"; curl -s --max-time 5 ifconfig.me; echo; cp /usr/bin/menu /usr/bin/menu.bak; sed -i 's|IPVPS=$(curl -s ifconfig.me)|IPVPS=$(cat /root/ip)|g; s|IPVPS=$(curl -s ipv4.icanhazip.com)|IPVPS=$(cat /root/ip)|g; s|IPVPS=$(curl -s ipinfo.io/ip)|IPVPS=$(cat /root/ip)|g' /usr/bin/menu; grep -n "IPVPS=" /usr/bin/menu; echo "---PATCH SCRIPT LAIN YANG SAMA---"; grep -rl "ipv4.icanhazip.com\|ipinfo.io/ip" /usr/bin/ 2>/dev/null | xargs sed -i 's|curl -s ipv4.icanhazip.com|cat /root/ip|g; s|curl -s ipinfo.io/ip|cat /root/ip|g' 2>/dev/null; echo "BERES"; menu
````

````
cat /root/server.pub; echo "---ENV---"; cat /root/slowdns.env.
````

````
systemctl stop slowdns; killall slowdns; killall -9 slowdns; systemctl stop systemd-resolved; systemctl disable systemd-resolved; sed -i 's/#*DNSStubListener=.*/DNSStubListener=no/' /etc/systemd/resolved.conf; echo "nameserver 1.1.1.1" > /etc/resolv.conf; ss -tulpn | grep 53; printf "1\n\n\nnsify.aryablitar.com\n\n" | bash /root/install.sh
````

````
sudo nmap -sU -p53 103.41.204.190
````
### restart slowdns
````
systemctl restart slowdns
systemctl restart badvpn
````


