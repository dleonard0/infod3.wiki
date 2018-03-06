<pre>info(1)                   BSD General Commands Manual                  info(1)

<b>NAME</b>
     <b>info</b> — access and modify shared key-value data

<b>SYNOPSIS</b>
     <b>info</b> [<b>-b</b>] [<b>-k</b>[<i>delim</i>]] [<b>-S</b> <i>host</i>[:<i>port</i>]] [<b>-t</b> <i>secs</i>]
          [[<b>-r</b>] <i>key</i> | [<b>-w</b>] <i>key</i>=<i>value</i> | <b>-d</b> <i>key</i> | <b>-s</b> <i>pattern</i>]...
          [<b>-A</b> | <b>-C</b>]

<b>DESCRIPTION</b>
     <b>info</b> is the client tool for the infod(8) information server.  It fetches
     and prints keyed values to its output, one per line, and can store new
     values against keys in the server.

     The arguments to <b>info</b> are grouped into options and commands.  The options
     are supplied first:

           <b>-b</b>          Print blank values for deleted keys.  The default is to
                       suppress output for deleted keys.

           <b>-k</b>[<i>delim</i>]   Prefix printed values with the key name and delimiter.
                       The default is to print values alone, one per line.  If
                       <i>delim</i> is omitted, a single space character is printed
                       between key and value.

           <b>-S</b> <i>host</i>[<i>:port</i>]
                       Connect to the infod(8) server using a binary TCP pro‐
                       tocol.  The default is to use an abstract unix(7) con‐
                       nection.

           <b>-t</b> <i>secs</i>     Specify the timeout in seconds for subscription <b>-s</b>
                       operations.  The default timeout of -1 means no time‐
                       out.

     The commands come next and are processed in order.  Each command flag
     correspond to a command message sent to the server.

           [<b>-r</b>] <i>key</i>    Reads and prints the returned value of a key.

           [<b>-w</b>] <i>key</i>=<i>value</i>
                       Writes the value against the key.  No output is gener‐
                       ated.

           <b>-d</b> <i>key</i>      Delets the value against the key.  No output is gener‐
                       ated.

           <b>-s</b> <i>pattern</i>  Subscribes to a key pattern.  <b>info</b> will initially print
                       all current keys matching the subscriptions.  Then it
                       will wait (up to the timeout), receiving and printing
                       key values as they change.  (See <i>PATTERNS</i>.)
     Two further command are provided for convenience:

           <b>-A</b>          Prints the value of every key.  This is exactly the
                       same as
                             -k= -t 0 -s *

           <b>-C</b>          Clear the database by subscribing to then deleting
                       every key.

   <b>CONNECTING</b>
     The <b>info</b> tool will retry connections to the server for approximately 90
     minutes.

   <b>PATTERNS</b>
     A key pattern is a UTF-8 string with some characters ("metchars") having
     special meaning:

           ( | ) * ? \

     The pattern is matched from left-to-right against each candidate key,
     succeding when the pattern matches an entire key.

     The elements of a pattern are:

           <i>c</i>          A regular (non-metachar) character matches itself.

           ?          Matches any single character.

           *<i>c</i>         Matches the shortest substring (including empty string)
                      up to and then including the next regular character <i>c</i>.

           *          A * at the end of a pattern or followed by | or ) greed‐
                      ily matches the rest of the key string.  Patterns con‐
                      taining ** or *( are invalid.  The pattern *? is equiva‐
                      lent to ?.

           (<i>x</i>|<i>y</i>|...)  A group matches the first matching branch of <i>x</i> <i>y</i> etc.
                      Once a branch is matched, subsequent branches are
                      ignored and matching continues after the closing ).
                      Parenthesised groups can be nested up to four deep.

           \<i>c</i>         Matches exactly the character <i>c</i> which may be a metachar.

     The greedy nature of * means that the pattern ‘iface.*.mtu’ will match
     the key ‘iface.eth0.mtu’ but not ‘iface.bridge0.port1.mtu’.  However, the
     pattern ‘iface.*’ will match both.

   <b>EXIT</b> <b>STATUS</b>
     <b>info</b> will exit 0 only when all operations were successful, and no deleted
     keys were received.

<b>SEE</b> <b>ALSO</b>
     infod(8), info_open(3)

<b>AUTHORS</b>
     David Leonard

LOCAL                          December 11, 2017                         LOCAL</pre>