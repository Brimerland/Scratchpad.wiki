When upgrading to 17.04 (original and mate) on my laptop the network wasn't functioning because of DNS resolve issues.
This was fixed by editing '/etc/systemd/resolved.conf'.
Add the following line: DNSSEC=no

Then the network issues were gone.