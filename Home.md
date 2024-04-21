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
    Core 1:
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
    Core 2:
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

    Core switches: 

    ```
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
1. Configure inter-VLAN routing


Finally:
1. Configure username/password