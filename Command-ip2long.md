ip2long
====

## NAME

***ip2long*** - convert between 32bit positive integer and IPv4 dotted address

## SYNOPSIS

```bash
ip2long -[hv] <IP address | Hostname | 32bit positive integer>
```

## DESCRIPTION

***ip2long*** command converts between 4byte positive integer address and IPv4 dotted address.

## OPTIONS

***-v***
> On defaults, ***ip2long*** print one of 4by64 positive integer or IPv4 dotted address.
If you give this option, print both.

***-h***
> print usage of ***ip2long***

## EXAMPLE

```bash
[root@host ~]$ ip2long oops.org
3555525093
[root@host ~]$
[root@host ~]$ ip2long -v oops.org
IPv4   : 211.237.1.229
LONGIP : 3555525093
[root@host ~]$
```

## AUTHORS
JoungKyun.Kim &lt;http://oops.org&gt;

## BUGS
Report to https://github.com/Joungkyun/libipcalc/issues

## COPYRIGHT
Copyright (c) 2016 JoungKyun.Kim &lt;http://oops.org&gt;

This api is follows ***LGPL*** 2.1