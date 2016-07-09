Boradcast API
===

## NAME
***broadcast*** - returns broadcast address with IP and network mask

## SYNOPSIS

```c
#include <ipclac.h>

unsigned long * broadcast (unsigned long ip, unsigned long mask)
```

## DESCRIPTION

***boradcast*** API returns broadcast address of subnet using with ip address and network mask

## RETURN VALUE

return 32 bit positive integers***"(unsigned long)"*** on success, and returns ***0*** on fails.


## EXAMPLE

```c
#include <ipcalc.h>

int main (void) {
    char * ip = "192.168.10.131";
    char * mask = "255.255.255.192";
    ulong r;

    r = broadcast (ip2long (ip), ip2long (mask));
    printf ("BROADCAST ADDRESS: %s\n", long2ip (r));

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
[[guess_netmask(3)|API-guess_netmask]], [[network(3)|API-network]]
