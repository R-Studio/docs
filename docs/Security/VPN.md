# VPN
## OpenVPN
### Connect to several VPN-Servers at the same time
To connect to several VPN-Servers with only one Windows VPN-Client, you have to create new `TAP-windows6` virtual network adapter.

- To create a `TAP-windows6 virtual network adapter`: Search `tap` in windows search and click **Add a new TAP-Windows6 virtual network adapter**
    ![](attachments/vpn-openvpn-tap-adapter.png)


### Increase inactivity Timeout
Add `reneg-sec 0` to your VPN configuration (`.ovpn`).