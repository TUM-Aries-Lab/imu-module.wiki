# I've reverted the configuration back to dynamic (DHCP) for now, because the static IP is not always available for the Jetson.

## Setting up a static address on Jetson
reference: https://f1tenth.readthedocs.io/en/foxy_test/getting_started/software_setup/optional_software_nx.html
1. Set a static IP address with command 
```bash
sudo nmcli c mod [CONNECTION_NAME] ipv4.address [NEW_ADDRESS]/[CIDR]
```
> *  [CONNECTION_NAME]: name of the wifi connection (look up with ```nmcli c show```). In this case it is ```eduroam```.
> *  [NEW_ADDRESS]/[CIDR]: static address and subnet mask. I have set it to ```10.183.225.212/20```.
2. Set the default get way
```bash 
sudo nmcli c mod [CONNECTION_NAME] ipv4.gateway [GATEWAY_IP]
```
> *  [CONNECTION_NAME]: same as above
> *  [GATEWAY_IP]: IP address of the default gateway (find default gateway using ```ip route show```). In this case it is ```10.183.239.254```.
3. Set the DNS server 
```bash 
sudo nmcli c mod [CONNECTION_NAME] ipv4.dns "[DNS_SERVER1]"
```
> *  [CONNECTION_NAME]: same as above
> *  [DNS_SERVERS]: comma-separated list of DNS server IP addresses. Common DNS servers are ```8.8.8.8``` and ```8.8.4.4```.
4. Set connection method to manual 
```bash
sudo nmcli c mod [CONNECTION_NAME] ipv4.method manual
```