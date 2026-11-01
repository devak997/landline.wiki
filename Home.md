Airtel Fibernet landline over SIP
=================================

**For educational purposes only. Unofficial and not encouraged: it may breach
your Airtel terms of service, and it only works with your own line and
credentials. Use at your own risk.**

Airtel Xstream Fiber delivers the landline as a SIP account on its IMS, carried
on a separate voice VLAN (usually 660) and reachable only from the home network,
not the public internet. With the Airtel ONT, or a third-party ONT in
transparent mode plus a router that routes that VLAN, the line can register on a
softphone (or the Landline app in this repo). Distilled from our setup and the
India Broadband Forum thread "Are VoIP Services or SIP Settings available in
Airtel Xstream Fiber Broadband".

Prerequisites
-------------

- An Airtel Fiber line with an active landline.
- Your SIP credentials: number, domain, proxy, password (see Setup).
- One of:
  - the Airtel-supplied ONT (reads its credentials from its own config), or
  - a third-party GPON ONT (e.g. TP-Link XZ000-G7) in transparent mode, plus a
    router that routes the voice VLAN (e.g. MikroTik).

See [Setup](Setup) and [Troubleshooting](Troubleshooting).
