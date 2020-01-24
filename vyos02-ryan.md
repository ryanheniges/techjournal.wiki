NAT for port 22 and 80, inbound eth0 to 10.0.5.100 (web01)

Guide from here: https://wiki.vyos.net/wiki/1.1.0/VRRP

* eth0
_set interfaces ethernet eth0 vrrp vrrp‐group 154_

_set interfaces ethernet eth0 vrrp vrrp‐group 154 virtual‐address 10.0.17.74/24_

_set interfaces ethernet eth0 vrrp vrrp‐group 154 preempt true_

_set interfaces ethernet eth0 vrrp vrrp‐group 154 priority 100_

_commit_

_save_

* eth1

_set interfaces ethernet eth0 vrrp vrrp‐group 10_

_set interfaces ethernet eth0 vrrp vrrp‐group 10 virtual‐address 10.0.5.1/24_

_set interfaces ethernet eth0 vrrp vrrp‐group 10 preempt true_

_set interfaces ethernet eth0 vrrp vrrp‐group 10 priority 100_

_commit_

_save_
