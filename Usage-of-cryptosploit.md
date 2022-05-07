🏃‍♀️ Usage of Cryptosploit
---

### Most popular commands.

#### help

Read more about any command
```
crsconsole> help
Documented commands (type help <topic>):
========================================
cd  exit  get  help  run  search  set  shell  unset  use
crsconsole> help search
        Search modules by keyword.
        Example: search rot
        
```

#### search

You can search modules by regular expressions
```
crsconsole> search rot
[>] Founded:
symmetric.rot
```

#### use

Then just type `use founded.module`
```
crsconsole> use symmetric.rot
[>] Loading module...
[>] Module loaded successfully
```

#### get

Get the module variables
```
crsconsole (symmetric.rot)> get
╒══════════╤════════════════════════════╤═════════════════════════════════════════════════════════════════╕
│ Name     │ Value                      │ Description                                                     │
╞══════════╪════════════════════════════╪═════════════════════════════════════════════════════════════════╡
│ mode     │ attack                     │ Operation mode. May be attack/decrypt/encrypt                   │
├──────────┼────────────────────────────┼─────────────────────────────────────────────────────────────────┤
│ key      │ 1                          │ Value of key                                                    │
├──────────┼────────────────────────────┼─────────────────────────────────────────────────────────────────┤
│ input    │                            │ Initial string                                                  │
├──────────┼────────────────────────────┼─────────────────────────────────────────────────────────────────┤
│ alphabet │ ABCDEFGHIJKLMNOPQRSTUVWXYZ │ Initial alphabet                                                │
├──────────┼────────────────────────────┼─────────────────────────────────────────────────────────────────┤
│ contains │                            │ Used in attack mode, algo will search this substring.           │
│          │                            │ If value is an empty string, all possible lines will be printed │
╘══════════╧════════════════════════════╧═════════════════════════════════════════════════════════════════╛
```

#### set

You can set module variables with `set variable value` command.
```
crsconsole (symmetric.rot)> set mode encrypt
[>] Setting mode -> encrypt
crsconsole (symmetric.rot)> set key 13
[>] Setting key -> 13
crsconsole (symmetric.rot)> set input test
[>] Setting input -> test
```

#### run

Type run to execute module functionality

```
crsconsole (symmetric.rot)> run
[+] Result:
grfg
```

### Shell commands

You can execute shell commands in the cryptosploit console.

```
crsconsole> echo "Hello, cryptosploit" > hello
[*] Executing 'echo "Hello, cryptosploit" > hello'
crsconsole> cat hello
[*] Executing 'cat hello'
Hello, cryptosploit
crsconsole> rm hello
[*] Executing 'rm hello'
```

### Summary

That's all the basics of cryptosploit usage.

To get more information about cryptosploit and writing of the modules check our modules [wiki](https://github.com/y73n0k/cryptosploit_modules/wiki) and [documentation](https://cryptosploit.re86.ru/).