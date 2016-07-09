is_ipv4 API
====

## NAME

***is_ipv4*** - validate IPv4 address or domain name

## SYNOPSIS

```c
#include <ipcalc.h>

short is_ipv4 (char * address, char * err)
```

## DESCRIPTION

***is_ipv4*** API checks whether IPv4 address or domain name is valid or invalid.
If 1st argument value is domain name, this value is converted IPv4 address.

## RETURN VALUE

If given value is valid, returns ***0***, otherwise returns ***1***.

If ***address*** is domain name, ***value of address*** is changed to ***IPv4 address***, and
***address*** is not valid address, ***value of address*** is changed to ***NULL***.

## EXAMPLE

```c
#include <ipcalc.h>

int main (void) {
    //char addr[16] = "192.168.0.1";
    char addr[16] = "oops.org";
    char err[1024];
    char ip[16] = { 0, };
    ulong r;

    strcpy (ip, addr);
    if ( is_ipv4 (ip, err) ) {
        fprintf (stderr, "%s -> %s\n", addr, err);
        return 1;
    }

    printf ("IP address of %s is %s\n", addr, ip);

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
[[valid_ip_address(3)|API-valid_ip_address]]