valid_ip_address API
====

## NAME

***valid_ip_address*** - validate IPv4 address or domain name

## SYNOPSIS

```c
#include <ipcalc.h>

short valid_ip_address (char * address, char * err)
```

## DESCRIPTION

***valid_ip_address*** API checks whether IPv4 address or domain name is valid or invalid.
If 1st argument value is domain name, this value is converted IPv4 address.

This api is ***deprecated*** on 1.0.3, and replace ***[[is_ipv4|API-is_ipv4]]*** api that has same proto type.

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
    if ( valid_ip_address (ip, err) ) {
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
[[is_ipv4(3)|API-is_ipv4]]