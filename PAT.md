* **PAT** stands for port address translation
* **Configuration: (config terminal mode)** 
* create an address pool called test using "ip nat pool test (lower ip) (higher ip) netmask (netmask)"
* configure an access-list, which sets what private ips can use a pool using "access-list (number) (name) (network address) (cisco subnet form)
* assign a pool and list to an interface: "ip nat inside source list (number) pool (name) overload"