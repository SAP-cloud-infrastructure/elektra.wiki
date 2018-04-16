This is a collection of ideas for making the ops job less annoying/more efficient (in no particular order).

## A) Automatic connectivity info and checks
1) Ping/SSH tool (triggered from Elektra) which tries to ping/ssh a server from within the server's private network and from outside the private network and prints the result (auto-add ssh/ping script to network node image?)
2) Show security group settings for a server: OpenStack side + VCenter side
3) Tool that takes a server, protocol and port and tells you whether the current configuration allows ingress/egress for that protocol/port combination (also for endusers)
4) Router sanity check from Elektra (without having to log into the hardware device)
5) Check ports and network and their connections
6) Display backend info for servers (e.g. which bb, which router, etc)

## B) Increase convenience for support/admins
1) 