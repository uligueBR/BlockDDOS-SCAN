# FiltraSynRst application

FiltraSynRst is an application to block DDOS-SCAN after first TCP
segments SYNC, from external source, and RESET+ACK, from your system.

## Scenario

Your system provides network services under random ports and protocols
(tcp, udp and sctp). These conditions are requested by server
applications developed by enterprise clients. If the services are using
fixed IP address and know ports then a set of firewall rules should
avoid attacks. However, home-router doesn't allow include or remove any
firewall rule and it is configured as NAT by default. Only a poor web
interface allow limited some configuration. The solution attempting the
requirements of client applications we define the system as DMZ. This
happen with some brazilian internet providers with the router installed
by them. Those applications is working fine but, under this scenario,
the system is subject to several kind of attacks.

DDOS and DDOS-SCAN are between them. So the source IP addresss may be
fake or not, taken network bandwith and compromising your IP
reputation, once the RESET+ACK is sending to the received SYNC source IP.

Also, at your private network, some systems may be compromised (due to
OSI level 8) and the network service system are subject to attack from
them, such as a "Friendly Fire" attacks.

There no way to stop DDOS without colaboration of internet provider.
Once that collaboration is not avaible then the solution was to
developed this application without lose enterprise clients.

## HOW IT WORKS

FiltraSynRst works with tcpdump. It receives the IP packs captured,
retrieves IP addresses (IPv4 or IPv6), and apply firewall rules at local
system, through iptables or nft, over tables/chains raw/PREROUTING and
filter/OUTPUT, with network block masks configurable by security manager.

## VERSION IN BASH AND C LANGUAGE

The first developed version was writen in bash language due to the
urgency. This version has some bugs but it is operational. It was
migrated to C language because the performace of bash version was not
enough to block under DDOS storm. Of coarse, the source code in C has
new bugs once it is an alpha release.

## REQUIREMENTS FOR COMPILING

Gnu GCC. The application was developed, compiled and tested under
linux kernel 6.8, but it can be compiled properly at older kernel
version (greater than 2.4).

## ADITIONAL SOFTWARE REQUIREMENT

FiltraSynRst requires:

* tcpdump, for network capturing
* iptables or nft, as firewall.
* doxygen, to create the documentation

## SECURITY CONCERNS

FiltraSynRst (and bash script version) runs under root privileges as
soon as tcpdump and iptables.

## SOURCE CODE

Source code is avaliable for download at URL:

http://guri.no-ip.org/filtrasynrst/

## USAGE

An minimum command line is:

tcpdump -i eth0 -n | filtrasynrst -i eth0

Running filtrasynrst without arguments will show a quick help. The
documentation describes a set of arguments.

## DOCUMETATION

The documention was written in doxygen syntax and is available at

http://guri.no-ip.org/filtrasynrst/doc/html

## MANTAINER

uligueBR. Project open for contribution.

## LICENSE

GNU Public License, version 3

