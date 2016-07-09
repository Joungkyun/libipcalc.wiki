prefix2long API
====

## NAME

***prefix2long*** - converts network prefix to long mask

## SYNOPSIS

```c
#include <ipcalc.h>

unsigned long prefix2long (short prefix");
```

## DESCRIPTION

***prefix2long*** api converts network prefix to 32bit positive integer mask.

## RETURN VALUE

return ***32 bit positive integer*** on success, and returns ***0*** on fails.

## EXAMPLE

```c
#include <ipcalc.h>

int main (void) {
    char * prefix = "24";
    ulong r;

    r = prefix2long ((short) atoi (prefix));
    printf ("LONG NETMASK: %ld\n", r);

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
[[long2prefix(3)|API-long2prefix]]
