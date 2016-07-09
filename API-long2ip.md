long2ip API
====

## NAME

***long2ip*** - convert Long IP(32bit positive integer) to IPv4 dotted ip address.

## SYNOPSIS

```c
#include <ipcalc.h>

char * long2ip (ulong longip);
char * long2ip_r (ulong longip, char * dest);
```

## DESCRIPTION

***long2ip*** api converts IPv4 address into a string in Internet standard
dotted format. The string is returned in a statically allocated
buffer, which subsequent calls will overwrite.

For thread safe problem of ***long2ip***, ***long2ip_r*** is supported. See also follow examples.

## RETURN VALUE

On success, return ***IPv4*** address, on failes returns ***0.0.0.0***.

Return value of ***long2ip_r*** is same value that allocated to 2th arguments

## EXAMPLE

```c
#include <ipcalc.h>

int main (void) {
    ulong addr = 3232235521UL;
    char * ip;
    char buf[16];

    ip = long2ip (addr);
    printf ("%s IPv4 addr: %s\\n", addr, ip);

    ip = long2ip_r (addr, buf);
    printf ("%s IPv4 addr: %s\\n", addr, ip);
    printf ("%s IPv4 addr: %s\\n", addr, buf);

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
[[ip2long(3)|API-ip2long]]