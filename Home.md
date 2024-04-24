# Campus network lab
1. Power on Core1, Core2, Access1, Access2, Access3 by drag and drop the power supply module. Power on Router0 by clicking turn on switch.
1. Set host names: (for Core1, Core2, Access1, Access2, Access3) 
    ```
    enable
    configure terminal
    hostname Core1
    end 
    wr
    ```
1. Disable unused interfaces

    `show ip interface brief` - for debug

    Access switches:

    ```
    configure terminal
    int range g1/0/1 - g1/0/24
    shutdown
    end
    configure terminal
    int range g1/1/1 - g1/1/4
    shutdown
    end
    configure terminal
    int range g1/0/1, g1/0/23, g1/0/24
    no shut 
    end
    ```
    Core1:
    ```
    configure terminal 
    int range g1/0/1 - 24
    shut
    end
    configure terminal 
    int range g1/1/1 - 4
    shut
    end
    conf t
    int range g1/0/1, g1/0/2, g1/0/3, g1/0/20, g1/0/23, g1/0/24
    no shut
    end
    ```
    Core2:
    ```
    configure terminal 
    int range g1/0/1 - 24
    shut
    end
    configure terminal 
    int range g1/1/1 - 4
    shut
    end
    conf t
    int range g1/0/1, g1/0/2, g1/0/3, g1/0/22, g1/0/23, g1/0/24
    no shut
    end
    ```

1. Create VLANs
    `show vlan brief`  - for debug
    `show vtp status` 

    Core switches: 

    ```
    conf t 
    vtp mode transparent
    vtp domain ccna
    conf t
    vlan 10
    end
    conf t
    vlan 20
    end
    conf t
    vlan 30
    end
    conf t
    vlan 100
    end
    ```

1. Configure IP addresses
    
    PC1
    ```
    IP address: 10.1.10.10 255.255.255.0
    default gateway: 10.1.10.254 (should be dynamic in case core switch 1 goes down)
    ```

    PC2
    ```
    IP address: 10.1.20.20 255.255.255.0
    default gateway: 10.1.20.254 (should be dynamic in case core switch 1 goes down)
    ```

    PC3
    ```
    IP address: 10.1.30.30 255.255.255.0
    default gateway: 10.1.30.254 (should be dynamic in case core switch 1 goes down)
    ```
    
    Server
    ```
    IP address: 10.1.100.100 255.255.255.0
    default gateway: 10.1.100.254 (should be dynamic in case core switch 1 goes down)
    ```
        
    Access1
    ```
    configure terminal
    int vlan 1
    ip address 10.1.1.1 255.255.255.0
    no shut
    end
    ```
    
    Access2
    ```
    configure terminal
    int vlan 1
    ip address 10.1.1.2 255.255.255.0
    no shut
    end
    ```
    
    Access3
    ```
    configure terminal
    int vlan 1
    ip address 10.1.1.3 255.255.255.0
    no shut
    end
    ```
    Core1
    ```
    configure terminal
    int vlan 1
    ip address 10.1.1.254 255.255.255.0
    no shut
    end
    configure terminal
    int vlan 10
    ip address 10.1.10.254 255.255.255.0
    no shut
    end
    configure terminal
    int vlan 20
    ip address 10.1.20.254 255.255.255.0
    no shut
    end
    configure terminal
    int vlan 30
    ip address 10.1.30.254 255.255.255.0
    no shut
    end
    configure terminal
    int vlan 100
    ip address 10.1.100.254 255.255.255.0
    no shut
    end
    ```

    Core2
    ```
    configure terminal
    int vlan 1
    ip address 10.1.1.253 255.255.255.0
    no shut
    end
    configure terminal
    int vlan 10
    ip address 10.1.10.253 255.255.255.0
    no shut
    end
    configure terminal
    int vlan 20
    ip address 10.1.20.253 255.255.255.0
    no shut
    end
    configure terminal
    int vlan 30
    ip address 10.1.30.253 255.255.255.0
    no shut
    end
    ```

1. Configure inter-VLAN routing
    
    Core1
    ```
    conf t
    ip routing
    ```

    Core2
    ```
    conf t
    ip routing
    ```
1. Set up VLAN access/trunk ports, assign vlans
    
    `show interfaces trunk` - for debug

    
    Access1 .. 3
    ```
    conf t
    int g1/0/1
    switchport mode access
    switchport access vlan 10
    end
    conf t
    int g1/0/23
    switchport mode trunk   
    end
    conf t
    int g1/0/24
    switchport mode trunk
    end
    ```

    Core1
    ``` 
    conf t
    int g1/0/20
    switchport mode access
    switchport access vlan 100
    end
    int range g1/0/1, g1/0/2, g1/0/3, g1/0/23, g1/0/24
    switchport trunk encapsulation dot1q
    switchport mode trunk
    ```
    Core2
    ```
    conf t
    int range g1/0/1, g1/0/2, g1/0/3, g1/0/23, g1/0/24
    switchport trunk encapsulation dot1q
    switchport mode trunk
    conf t 
    int g1/0/22
    switchport mode access
    switchport access vlan 1
    ```
1. Router
    ```
    conf t 
    int range g0/0/0 - 1 
    no shut
    end
    ```
1. Optimizer spanning tree

    make switch a root in vlan 1

    Core1
    ```
    spanning-tree vlan 1,10,30 priority 0
    spanning-tree vlan 20,100 priority 4096
    ```

    Core2
    ```
    spanning-tree vlan 1,10,30 priority 4096
    spanning-tree vlan 20,100 priority 0
    ```
1. Ether channel (L2 Etherchannel)

    Core1, Core2

    `show etherchannel summary`, `show etherchannel port-channel` - for debug

    (should be done on the Port Channel logical interface)
    ```
    conf t
    int range g1/0/23 - 24
    shut
    switchport mode trunk
    channel-group 1 mode active
    no shut
    ```
   
    (quicker converge of rspt)

    ```
    conf t
    int range g1/0/23 - 24
    spanning-tree link-type point-to-point
    int port-channel 1
    spanning-tree link-type point-to-point
    switchport mode trunk 
    ```

    `show spanning-tree vlan 1` - for debug

    `show interfaces port-channel 1 status` - also for debug

Finally:
1. Configure username/password
    ```
    enable
    conf t
    enable pass cisco
    line vty 0 4
    login
    password cisco
    ```