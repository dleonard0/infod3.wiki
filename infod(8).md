<pre>infod(8)                  BSD System Manager's Manual                 infod(8)

<b>NAME</b>
     <b>infod</b> — key-value server

<b>SYNOPSIS</b>
     <b>infod</b> [<b>-f</b> <i>dbfile</i>] [<b>-i</b>] [<b>-s</b>] [<b>-p</b> <i>port</i>] [<b>-v</b>]

<b>DESCRIPTION</b>
     <b>infod</b> is a key-value storage server.

     The options are:

           <b>-f</b> <i>dbfile</i>   Path to a database file.  The file will be created if
                       missing or empty.

           <b>-i</b>          Accept text protocol commands on standard input.

           <b>-s</b>          Use syslog(3) for messages, instead of standard error.

           <b>-p</b> <i>port</i>     Listen on TCP <i>port</i> for binary and text protocol connec‐
                       tions.

           <b>-v</b>          Increase verbosity.

<b>SEE</b> <b>ALSO</b>
     info(1), info_open(3)

<b>AUTHORS</b>
     David Leonard

LOCAL                          December 11, 2017                         LOCAL</pre>
