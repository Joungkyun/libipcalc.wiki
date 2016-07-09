guess_netmask API
====

## NAME

***guess_netmask*** - returns minimum subnet mask that include range of ip address.

## SYNOPSIS

```c
#include <ipcalc.h>

unsigned long guess_netmask (ulong start , ulong  end)
```

## DESCRIPTION

***guess_netmask*** API returns minimum subnet mask of subnet that includes given ip range.

## RETURN VALUE

if success, returns ***32bit positive integer***, and returns ***0*** on fails.

## EXAMPLE

```c
#include <ipcalc.h>

int main (void) {
    char * start = "192.168.10.131";
    char * end   = "192.168.10.144";
    ulong r;

    r = guess_netmask (ip2long (start), ip2long (end));
    printf ("SUBNET MASK: %s\n", long2ip (r));

    return 0;
}
```

## AUTHORS
JoungKyun.Kim &lt;http://oops.org&gt;

## BUGS
Report to https://github.com/Joungkyun/libipcalc/issues

## COPYRIGHT
Copyright (c) 2016 JoungKyun.Kim &lt;http://oops.org&gt;

This api is follows ***LGPL*** 2.1

## SEE ALSO
[[ip2long.3|API-ip2long]], [[long2ip.3|API-long2ip]]