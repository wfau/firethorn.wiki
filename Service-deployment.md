
The configuration for these machines comes from a private `git` repository, a copy of which is installed at `/var/local/projects/heliodines/git`.

## Physical machines

The physical hyper-visor machine `trop01` has 2 physical network interfaces named `br0` and `br1`.

```
#[user@trop02]

    /sbin/ifconfig

        br0     Link encap:Ethernet  HWaddr 0c:c4:7a:35:12:06  
                inet addr:129.215.175.97  Bcast:129.215.175.255  Mask:255.255.255.0
                inet6 addr: fe80::ec4:7aff:fe35:1206/64 Scope:Link
                ....

        br1     Link encap:Ethernet  HWaddr 0c:c4:7a:35:12:07  
                inet addr:192.168.137.233  Bcast:192.168.137.255  Mask:255.255.255.0
                inet6 addr: fe80::ec4:7aff:fe35:1207/64 Scope:Link
                ....
```

Interface `br0` is connected to the local VLAN created for the rack of machines in the ROE machine room, and interface `br1` is connected to the internal VLAN for the SQLServer databases.

The source configuration for these interfaces comes from the private `git` repository at `/var/local/projects/heliodines/git/src/cfg/tropo/trop02/etc/network/interfaces`.

```
#[user@trop02]

    less /var/local/projects/heliodines/git/src/cfg/tropo/trop02/etc/network/interfaces 

        # This file describes the network interfaces available on your system
        # and how to activate them. For more information, see interfaces(5).

        # The loopback network interface
        auto lo
        iface lo inet loopback

        # Public interface
        auto br0
        iface br0 inet static
            address   129.215.175.97
            netmask   255.255.255.0
            network   129.215.175.0
            gateway   129.215.175.126
            broadcast 129.215.175.255
            # dns-* options are implemented by the resolvconf package, if installed
            dns-nameservers 195.194.120.1 195.194.120.2
            dns-search roe.ac.uk
            # Configure bridge port and STP.
            bridge_ports eth0
            bridge_fd 0
            bridge_stp off
            bridge_maxwait 0

        # Private interface
        auto br1
        iface br1 inet static
            address   192.168.137.233
            netmask   255.255.255.0
            network   192.168.137.0
            broadcast 192.168.137.255
            # Configure bridge port and STP.
            bridge_ports eth1
            bridge_fd 0
            bridge_stp off
            bridge_maxwait 0
```

Both of these interfaces are configured as bridges with static IP addresses, allowing them to be used as routes to access other hosts on the other networks.

Interface `br0` is allocated an external public IP address `129.215.175.97` that can be accessed from the public internet.

Interface `br1` is allocated an internal IP address `192.168.137.233` on the `192.168.137.0` network, providing access to the SQLServer databases.

Each of these interfaces also has a corresponding internal port that inherits the MAC address and IP address of the bridge, creating an internal interface that the OS on the physical hyper-visor machine itself can use.

```
#[user@trop02]

    /sbin/ifconfig

        eth0    Link encap:Ethernet  HWaddr 0c:c4:7a:35:12:06  
                ....

        eth1    Link encap:Ethernet  HWaddr 0c:c4:7a:35:12:07  
                ....
```

## Virtual machines

## TAP services

