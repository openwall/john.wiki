- Install an [editorconfig plugin](https://editorconfig.org/#download) to your favorite editor (if needed)

- Consider installing the [pre-commit hook](https://github.com/magnumripper/JohnTheRipper/blob/bleeding-jumbo/.pre-commit.sh)

- When to use [Split vs. Prepare](https://github.com/magnumripper/JohnTheRipper/wiki/split()-vs.-prepare())

- Do not add commented-out options in john.conf, see [#3598](https://github.com/magnumripper/JohnTheRipper/issues/3598)

```c
/* Crackpot[tm] debug hack for valid() by magnum */
#define goto if(fprintf(stderr,"%s fail line %d at token '%s', rest '%s'\n",__FUNCTION__,__LINE__,ptr,ctcopy))goto
```
This assumes the "fails" are using eg. `goto error;`, but this can obviously be modified to work with `return 0;` as well:
```c
#define return if(fprintf(stderr,"%s fail at %s:%d\n",__FUNCTION__,__FILE__,__LINE__))return
```
Note to self: Do not forget to `#undef goto` and/or `#undef return` after the function / before any `return 1;` 🤣 