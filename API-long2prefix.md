long2prefix API
====

## NAME

***long2prefix*** - Converts 32bit positive integer netmask to decimical prefix

## SYNOPSIS

```c
#include <ipcalc.h>

short long2prefix (ulong mask)
```

## DESCRIPTION

***long2prefix*** api converts long netmask to decimical prefix.

## RETURN VALUE

***cidr*** prefix value that has short casting

## EXAMPLE

```c
#include <ipcalc.h>

int main (void) {
    long mask = guess_netmask ('1.1.1.1', '1.1.1.10');
    short r;

    r = long2prefix (mask);
    printf ("Network Prefix: %d\n", r);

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
[[prefix2long(3)|API-prefix2long]], [[guess_netmask(3)|API-guess_netmask]]
