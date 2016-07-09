netcalc
====

## NAME

***netcalc*** - Caculating utility for network

## SYNOPSIS

```bash
netcalc -[abhmnps] IPADDR/[mask|prefix]
netcalc -[abhmnps] StartIP EndIP
```

## DESCRIPTION

***netcalc*** provides  a simple way to calculate IP information for a host.  The various options specify what information ipcalc should display on standard out. Multiple options may be specified.  An IP address to operate on must always be specified.  Most operations also require a netmask or a CIDR prefix as well.

## OPTIONS

***-a***
> sames ***-bmnp***. print all options

***-b***
> print ***broadcast address***

***-h***
> print usage of ***netcalc***

***-m***
> print ***subnet mask address***

***-n***
> print ***network address***

***-p***
> print ***CIDR***(network prefix)

***-s***
> print as ***shell variable*** format


## EXAMPLE

```bash
[root@host ~]$ netcalc -a 192.168.0.5/27
192.168.0.0
192.168.0.31
255.255.255.224
27
[root@host ~]$  netcalc -b 192.168.0.5 192.168.0.14
192.168.0.15
[root@host ~]$ netcalc  -h
netcalc v1.0.3: get network informations
Usage: netcalc [option] ipaddress/[mask|prefix]
       netcalc [option] StartIP EndIP
Options:
         -h, --help             print this message
         -b, --broadcast        print broadcast
         -n, --network          print network
         -m, --mask             print network mask
         -p, --prefix           print network prefix
         -s, --shell-format     print shell format
         -a, --all              print all
[root@host ~]$ netcalc -m 192.168.0.5 192.168.0.14
255.255.255.240
[root@host ~]$ netcalc -n 192.168.0.5 192.168.0.14
192.168.0.0
[root@host ~]$ netcalc -p 192.168.0.5 192.168.0.14
28
[root@host ~]$ netcalc -sa 192.168.0.5 192.168.0.14
NETWORK=192.168.0.0
BROADCAST=192.168.0.15
NETMASK=255.255.255.240
PREFIX=28
[root@host ~]$
```

## AUTHORS
JoungKyun.Kim &lt;http://oops.org&gt;

## BUGS
Report to https://github.com/Joungkyun/libipcalc/issues

## COPYRIGHT
Copyright (c) 2016 JoungKyun.Kim &lt;http://oops.org&gt;

This api is follows ***LGPL*** 2.1
