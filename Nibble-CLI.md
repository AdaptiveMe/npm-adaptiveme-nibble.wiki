# Command Line Interface

### Command Line Parameters
```bash 
usage: Nibble [-a <version>] [-d <id>] [-h] [-l <type>] [-p <uri>] [-v] [-w <boolean>]
Parameters:
 -a,--api <version>       Adaptive API level to emulate.
                          Default: 2.2.0
 -d,--device <id>         Launch emulator with given device id (id retrieved from --list option).
                          Default: Will launch a cool smartphone.
 -h,--help                Print help usage message message.
 -l,--list <type>         List devices for type [all, generic, wearable, smartphone, tablet, browser, desktop, television].
                          Default: all
 -p,--path <uri>          Launch emulator with given URI (if URI is file://, you can combine this with the -w option.
                          Default: file:///<localdir>/index.html
 -v,--version             Print the version information and exit.
 -w,--watcher <boolean>   Watch local resources and reload emulator on changes.
                          Default: false
```