### PuTTY Configuration
```
Window -> Translation -> Remote character set = UTF-8
Window -> Translation -> Handling of line drawing characters = Use unicode line drawing code points
Connection -> Data -> Terminal-type string = putty-256color
```

### Remote host configuration
add to ~/.bashrc

```bash
export LC_ALL=en_US.utf8
export NCURSES_NO_UTF8_ACS=1
```

### Sources

* https://sanctum.geek.nz/arabesque/putty-configuration/
* https://thesorcerer.wordpress.com/2015/04/01/how-to-solve-some-graphical-issues-with-putty-utf8-and-ncurses/