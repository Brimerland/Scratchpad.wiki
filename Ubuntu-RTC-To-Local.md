Using a dual (or multi) boot system can cause a confict between the installed OSes when it comes to interpreting the realtime clock (RTC). 

Windows defaults to local time zone.
Ubuntu defaults to universal time zone (UTC).

UTC would be the better choice but it is easier to change Ubuntu to use the local time zone than the other way around.
So execute the command below and all OSes should show the same time.

{{{
timedatectl set-local-rtc 1
}}}
