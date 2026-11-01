Setup
=====

SIP details
-----------

Values vary by circle:

- Domain:   <circle>.ims.airtel.in   (ap, ka, rj, wb, hp, ...)
- Proxy:    two P-CSCF IPs in 10.x
- VLAN:     660 (run a VLAN scan if unsure; a few areas differ)
- Username: +91<number>
- Auth ID:  +91<number>@<circle>.ims.airtel.in
- Password: Airtel's old default is "Nokia@1", set regardless of ONT brand.
            Airtel has begun changing it per line, so read yours from the ONT.

Read them from the Airtel ONT: its VoIP/WAN pages, or Maintenance > Logs search
for "SIP", or an exported config. The voice WAN carries a static IP, mask and
gateway in the 100.x range, plus host routes to the two P-CSCF IPs.

Network (MikroTik)
------------------

ONT in transparent mode, VLAN 660 tagged toward the router:

    /interface vlan add name=vlan660-voice interface=ether1 vlan-id=660
    /ip address add address=<VOICE_IP>/<MASK> interface=vlan660-voice
    /ip route add dst-address=10.0.0.0/8 gateway=<VOICE_GW>
    /ip firewall nat add chain=srcnat out-interface=vlan660-voice action=masquerade
    /ip dns static add name=<circle>.ims.airtel.in address=<PROXY_IP>

Use the voice IP, mask and gateway the ONT was provisioned with. If internet
works and the route is present, registration usually works.

Softphone
---------

- Domain / registrar: <circle>.ims.airtel.in (or the proxy IP directly)
- Username: +91<number>   Auth ID: +91<number>@<circle>.ims.airtel.in
- Password: from the ONT
- Transport: UDP, port 5060
- Outbound proxy: the primary P-CSCF IP
- On a PC, add a hosts entry mapping the domain to the proxy IP.

Dial outgoing numbers with a leading 0 (0XXXXXXXXXX). Airtel's IMS allows only
one registered device at a time.

Our setup (worked example, educational only)
--------------------------------------------

- Circle: Andhra Pradesh. ISP ONT replaced with a TP-Link XZ000-G7 in
  transparent mode; router a MikroTik hEX S.
- Domain: <circle>.ims.airtel.in. P-CSCF: <PCSCF_1> and <PCSCF_2>, UDP 5060.
  Both P-CSCF addresses are 10.x and are shared circle-wide; discover yours
  by resolving the IMS domain on the voice VLAN.
- Voice VLAN 660, with a provisioned static voice IP and gateway handed out
  by your OLT (a 100.64.0.0/10 carrier-NAT address). These are line-specific,
  so read your own from the ONT rather than copying any value.
- On the hEX S:

      /interface vlan add name=vlan660-voice interface=ether1 vlan-id=660
      /ip address add address=<VOICE_IP>/<prefix> interface=vlan660-voice
      /ip route add dst-address=10.0.0.0/8 gateway=<VOICE_GW>
      /ip firewall nat add chain=srcnat out-interface=vlan660-voice action=masquerade
      /ip dns static add name=<circle>.ims.airtel.in address=<PCSCF_1>

  From the LAN, both P-CSCF IPs ping, and a SIP OPTIONS probe returns the IMS
  "407 Proxy Authentication Required", confirming the path. The voice IP,
  gateway, number and password are all line-specific and are not published
  here.
