# Erroneous Deny Rule in Standard ACL Blocks Workstations

BuildTheNet · Verified

Access list 20 blocks only the quarantined laptop; the development team reaches MIA-Target-Server.

## Objective

MIA-Dev-PC and the rest of the development LAN reach MIA-Target-Server again · MIA-Quarantine-Laptop stays blocked

## Starting state

Yesterday security asked for one compromised laptop, MIA-Quarantine-Laptop (192.168.141.66), to be cut off from MIA-Target-Server. Today the whole development team is blocked too. Syslog: '%SEC-6-IPACCESSLOGS: list 20 denied 192.168.141.10 1 packet'.

## Commands and actions

    MIA-RTR-Filter# enable
    MIA-RTR-Filter# show access-lists 20
    MIA-RTR-Filter# configure terminal
    MIA-RTR-Filter# ip access-list standard 20
    MIA-RTR-Filter# 5 deny host 192.168.141.66 log
    MIA-RTR-Filter# no 10
    MIA-RTR-Filter# exit
    MIA-RTR-Filter# end
    MIA-RTR-Filter# show access-lists 20
    MIA-RTR-Filter# configure terminal
    MIA-RTR-Filter# ip access-list standard 20
    MIA-RTR-Filter# 5 deny host 192.168.141.66 log
    MIA-RTR-Filter# no 10
    MIA-RTR-Filter# exit
    MIA-RTR-Filter# end
    MIA-RTR-Filter# show access-lists 20
    MIA-RTR-Filter# show running-config
    MIA-RTR-Filter# configure terminal
    MIA-RTR-Filter# no access-list 20
    MIA-RTR-Filter# access-list 20 deny 192.168.141.66 0.0.0.0
    MIA-RTR-Filter# access-list 20 permit any
    MIA-RTR-Filter# interface Gi0/0
    MIA-RTR-Filter# ip access-group 20 in
    MIA-RTR-Filter# exit
    MIA-RTR-Filter# end
    MIA-RTR-Filter# show access-lists 20
    MIA-Dev-PC# ping 10.50.0.2
    MIA-Quarantine-Laptop# ping 10.50.0.2

## Final verified state

Access list 20 blocks only the quarantined laptop; the development team reaches MIA-Target-Server.

Skills practiced — Incident response, LAN, ACL

882 s · 70 XP · 2 day streak

https://www.buildthenet.io/live
