# ShmMem

Gambas3 Component to Use Linux Shared Memory Functions

This can be used to store any valid gambas object or variable type.
Allows the use of both named and un-named shared 
memory segments. This allows fast communicate between local tasks or applications
on a machine. Changes in variables can be used to trigger notifications to
apps/task having registerd for those notifications.

This is the next iteration of the Gambas 3 shared memory component. It is targeted at the 
gambas 3.19 and forward. If you need Shared memory for earlier versions please see the 
SharedMemory component containded in this repository.

This version moves to create a symbol table using local hash functions

Run the demo by
1) Project->make executable
2) right click on Data->Demo directory
3) Select -> open in file manager
4) In your file manger open a terminal for each demo user
5) run ./demo_user1, 2 and 3
6) enter variable change to user1 screen, see all terminals change

The [Installation](https://github.com/justlostintime/ShmMem/wiki/Installation) page of the wiki has the steps for Linux Mint,
Ubuntu, Debian and Fedora with apt and dnf. Or download a package, for example for Ubuntu 24.04 (all of them are in the
[PPA repository](https://github.com/justlostintime/ppa)):

    curl -LO https://github.com/justlostintime/ShmMem/releases/download/v2.4.4-3/westwood-shmmem_2.4.4-0ubuntu3_all.deb
    sudo apt install ./westwood-shmmem_2.4.4-0ubuntu3_all.deb

## License

Copyright (C) Brian G

ShmMem is free software: you can redistribute it and/or modify it under the terms of the GNU General Public License
as published by the Free Software Foundation, either version 2 of the License, or (at your option) any later
version. It is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied
warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the [GNU General Public License](LICENSE).
