# FiltraSynRst application

FiltraSynRst is an application to block DDOS-SCAN after first TCP segments SYNC, from external source, and RESET+ACK, from your system.

## Scenario

Your system provides network services under know ports but the home-router doesn't allow you include firewall rules. This happen with
some brazilian internet providers with the router installed by them. Network services only works under DMZ configuration (only this
option is available).

Under this scenario your system is subject to attacks. DDOS-SCAN is a spoofing. So the source IP addresss may be fake or not, taken
network bandwith and compromising your IP reputation, once the RESET+ACK is sending to the received SYNC source IP.

Also, at your private network, some systems may be compromised (due to OSI level 8) and the network service system are subject to attack from them,
such as a "Friendly Fire" attacks.

There no way to stop DDOS without colaboration of internet provider. Once that is not avaible then the solution was 
to developed this application.

## HOW IT WORKS

FiltraSynRst works with tcpdump. It receives the IP packs captured, retrieves IP addresses (IPv4 or IPv6), and apply firewall
rules at local system, through iptables or nft, over tables/chains raw/PREROUTING and fiter/OUTPUT, with network block masks
configurable by security manager.

## VERSION IN BASH AND C LANGUAGE

The first developed version was writen in bash language due to the urgency. This version has some bugs but it is operational.
It was migrated o C language because the performace of bash version was not enough to block under DDOS storm. 
Of coarse, the source code in C has new bugs once it is an alpha release.

## REQUIREMENTS FOR COMPILING

Gnu GCC. The application was developed, compiled and tested under linux kernel 6.4, but can be compiled properly at older
kernel version (greater than 2.4).

## ADITIONAL SOFTWARE REQUIREMENT

FiltraSynRst requires:

* tcpdump, for network capturing
* iptables or nft, as firewall.
* doxygen, to create the documentation

## SECURITY CONCERNS

FiltraSynRst (and bash script version) runs under root privileges as soon as tcpdump and iptables.

## DOCUMETATION

The documention was writen in doxygen syntax. 

## MANTAINER

uligueBR. Project open for contribution.

## LICENSE

GNU Public License, version 3
