Troubleshooting
===============

403 Forbidden after the 401 challenge
  Wrong or changed password. "Nokia@1" is Airtel's old default; newer or updated
  lines have a per-line password. Read the current one from the ONT while it is
  online and synced. A digest that reaches the server and is refused means the
  password is wrong, not the client.

Cannot reach the SIP servers
  The P-CSCF IPs (10.x) live only on the voice VLAN. Add the static route to the
  10.x subnet via the voice gateway.

Registers but outgoing calls fail
  Prefix a 0 to the dialled number. Turn off SIP ALG on any router in the path.

Incoming calls do not ring, or drop in 1-2 seconds
  Behind NAT, forward UDP 5060 and the RTP range to the client, scoped to the
  proxy source address. Do not register the same line on two devices.

Call drops every few minutes
  The ONT keeps re-registering the same account (registration collision). Use
  the softphone only, and stop the ONT from registering the line.

Locked ISP ONT
  Some ONTs hide the config and credentials. A third-party ONT in transparent
  mode with your own router avoids that, but you still need the SIP password.
