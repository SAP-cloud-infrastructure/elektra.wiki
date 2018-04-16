This is a collection of ideas for making the ops job less annoying/more efficient (in no particular order).

## 1) Automatic connectivity checks
* Ping/SSH tool (triggered from Elektra) which tries to ping/ssh a server from within the server's private network and from outside the private network and prints the result (auto-add ssh/ping script to network node image?)
* Show security group settings for a server: OpenStack side + VCenter side
* Tool that takes a server, protocol and port and tells you whether the current configuration allows ingress/egress for that protocol/port combination (also for endusers)
* Router sanity check from Elektra
