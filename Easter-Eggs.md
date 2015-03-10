> [12:16 AM] Frossie ...: @jonathan you might be interested in this style of documentation: advice, then consequences of failure to follow said advice:
> [12:16 AM] Frossie ...: address_verify_map (default: see "postconf -d" output)

> > Lookup table for persistent address verification status storage. The table is maintained by the verify(8) service, and is opened before the process releases privileges. [...]

> > Specify a location in a file system that will not fill up. If the database becomes corrupted, the world comes to an end.

> [12:18 AM] Frossie ...: We totally need to sneak that in in the Qserv documentation. But replacing 'world' with 'observable universe down to a magnitude of 26'