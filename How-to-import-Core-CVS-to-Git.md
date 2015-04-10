- install cvsps **version 2** as v3 breaks cvsimport

```
$ cat authors.txt 
solar=Solar Designer <solar@openwall.com>

$ git cvsimport -d :pserver:anoncvs@anoncvs.owl.openwall.com/cvs -C TARGETDIR -r cvs -k -A authors.txt Owl/packages/john/john
```