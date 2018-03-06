<pre>LIBINFO(3)               BSD Library Functions Manual               LIBINFO(3)

<b>NAME</b>
     <b>libinfo.a</b> — library routines for key-value-notify service

<b>SYNOPSIS</b>
     <b>#include</b> <b><lt;libinfo.h>gt;</b>

   <b>SIMPLE</b> <b>USE</b>
     <i>char</i> <i>*</i>
     <b>info</b><i>_</i><b>reads</b>(<i>const</i> <i>char</i> <i>*key</i>, <i>char</i> <i>*buf</i>, <i>unsigned</i> <i>int</i> <i>bufsz</i>);

     <i>int</i>
     <b>info</b><i>_</i><b>writes</b>(<i>const</i> <i>char</i> <i>*key</i>, <i>const</i> <i>char</i> <i>*strval</i>);

     <i>int</i>
     <b>info</b><i>_</i><b>delete</b>(<i>const</i> <i>char</i> <i>*key</i>);

     <i>int</i>
     <b>info</b><i>_</i><b>exists</b>(<i>const</i> <i>char</i> <i>*key</i>);

   <b>BINARY</b> <b>VALUE</b> <b>USE</b>
     <i>int</i>
     <b>info</b><i>_</i><b>read</b>(<i>const</i> <i>char</i> <i>*key</i>, <i>char</i> <i>*buf</i>, <i>unsigned</i> <i>int</i> <i>bufsz</i>);

     <i>int</i>
     <b>info</b><i>_</i><b>write</b>(<i>const</i> <i>char</i> <i>*key</i>, <i>const</i> <i>char</i> <i>*val</i>, <i>unsigned</i> <i>int</i> <i>valsz</i>);

   <b>BULK</b> <b>USE</b>
     struct info_bind {
         const char *key;        /* NULL for sentinel entry */
         char *value;            /* NULL for delete */
         unsigned int valuesz;
     }

     <i>int</i>
     <b>info</b><i>_</i><b>readv</b>(<i>struct</i> <i>info_bind</i> <i>*binds</i>, <i>char</i> <i>*buf</i>, <i>unsigned</i> <i>int</i> <i>bufsz</i>);

     <i>int</i>
     <b>info</b><i>_</i><b>writev</b>(<i>const</i> <i>struct</i> <i>info_bind</i> <i>*binds</i>);

   <b>TRANSACTIONS</b>
     <i>int</i>
     <b>info</b><i>_</i><b>tx</b><i>_</i><b>begin</b>();

     <i>int</i>
     <b>info</b><i>_</i><b>tx</b><i>_</i><b>read</b>(<i>const</i> <i>char</i> <i>*key</i>);

     <i>int</i>
     <b>info</b><i>_</i><b>tx</b><i>_</i><b>write</b>(<i>const</i> <i>char</i> <i>*key</i>, <i>const</i> <i>char</i> <i>*value</i>, <i>unsigned</i> <i>int</i> <i>valuesz</i>);

     <i>int</i>
     <b>info</b><i>_</i><b>tx</b><i>_</i><b>delete</b>(<i>const</i> <i>char</i> <i>*key</i>);

     <i>int</i>
     <b>info</b><i>_</i><b>tx</b><i>_</i><b>sub</b>(<i>const</i> <i>char</i> <i>*pattern</i>);

     <i>int</i>
     <b>info</b><i>_</i><b>tx</b><i>_</i><b>unsub</b>(<i>const</i> <i>char</i> <i>*pattern</i>);

     <i>int</i>
     <b>info</b><i>_</i><b>tx</b><i>_</i><b>commit</b>(<i>int</i> <i>(*cb)(const</i> <i>char</i> <i>*k</i>, <i>const</i> <i>char</i> <i>*v</i>, <i>unsigned</i> <i>int</i> <i>vs)</i>);

   <b>NOTIFICATIONS</b>
     <i>int</i>
     <b>info</b><i>_</i><b>sub</b><i>_</i><b>wait</b>(<i>int</i> <i>(*cb)(const</i> <i>char</i> <i>*k</i>, <i>const</i> <i>char</i> <i>*v</i>, <i>unsigned</i> <i>int</i> <i>vs)</i>);

   <b>CALLBACK-SAFE</b>
     <i>int</i>
     <b>info</b><i>_</i><b>cb</b><i>_</i><b>read</b>(<i>const</i> <i>char</i> <i>*key</i>);

     <i>int</i>
     <b>info</b><i>_</i><b>cb</b><i>_</i><b>sub</b>(<i>const</i> <i>char</i> <i>*pattern</i>);

     <i>int</i>
     <b>info</b><i>_</i><b>cb</b><i>_</i><b>unsub</b>(<i>const</i> <i>char</i> <i>*pattern</i>);

     <i>void</i>
     <b>info</b><i>_</i><b>cb</b><i>_</i><b>close</b>();

   <b>LOW</b> <b>LEVEL</b>
     <i>const</i> <i>char</i> <i>*</i>
     <b>info</b><i>_</i><b>get</b><i>_</i><b>last</b><i>_</i><b>error</b>();

     <i>int</i>
     <b>info</b><i>_</i><b>open</b>(<i>const</i> <i>char</i> <i>*server</i>);

     <i>extern</i> <i>unsigned</i> <i>int</i> <i>info_retries;</i>

     <i>void</i>
     <b>info</b><i>_</i><b>close</b>();

     <i>int</i>
     <b>info</b><i>_</i><b>fileno</b>();

<b>DESCRIPTION</b>
   <b>INTRODUCTION</b>
     <b>libinfo</b> provides a client C API to the infod(8) service, a locally-shared
     key-value store.

     This client API can synchronously read and write key values and invoke
     callback functions on asynchronous changes in the store.

     <i>Keys</i> are NUL-terminated UTF-8 strings, while <i>values</i> are arbitrary binary
     data.  Values may be updated or deleted in any order, while key names
     remain fixed once created.  The combined size of any key with its value
     is limited to 65535 bytes including the key's trailing NUL.

   <b>ERROR</b> <b>HANDLING</b>
     In the event of an error, these library functions will either return -1
     or NULL and set <i>errno</i> to an indicative value.

   <b>INITIALISATION</b>
     <b>libinfo</b> needs no initialisation.  The library will connect on demand to
     the infod(8) server.  See <b>info</b><i>_</i><b>open</b>() for details.

   <b>SIMPLE</b> <b>USE</b>
     <b>info</b><i>_</i><b>writes</b>() updates the value of <i>key</i> with the string <i>strval</i>.  The
     trailing NUL is not stored.  If <i>strval</i> is NULL, the key is deleted.

     <b>info</b><i>_</i><b>reads</b>() reads the last value written to <i>key</i> and stores it, NUL-ter‐
     minated, into buffer <i>buf</i>.  If the key does not exist or has been deleted,
     <b>info</b><i>_</i><b>reads</b>() returns NULL and sets <i>errno</i> to ENOENT.

     <b>info</b><i>_</i><b>delete</b>() deletes the <i>key</i> from the server.

     <b>info</b><i>_</i><b>exists</b>() tests if the key has a value stored in it.  It returns 0 or
     1, or -1 on error.

   <b>BINARY</b> <b>VALUES</b>
     <b>info</b><i>_</i><b>read</b>() and <b>info</b><i>_</i><b>write</b>() read and write binary values to keys.

     Because the server and all clients are local, host-endian layout of val‐
     ues can be used.

   <b>BULK</b> <b>USE</b>
     <b>info</b><i>_</i><b>readv</b>() and <b>info</b><i>_</i><b>writev</b>() are used to access and update values
     coherently, which is to say all-at-once.  The reads (or writes) are
     grouped into a transaction so that other clients either see the entire
     update or none of the update.

     These functions guarantee that a collection of keys are read or written
     together on the server with no intervening operations.

     In the info_bind structure, a NULL in the <i>value</i> field indicates the key
     does not exists, or should be deleted.

   <b>TRANSACTIONS</b>
   <b>NOTIFICATIONS</b>
   <b>CALLBACK-SAFE</b>
   <b>LOW</b> <b>LEVEL</b>
     <b>info</b><i>_</i><b>get</b><i>_</i><b>last</b><i>_</i><b>error</b>() returns the last error message received by the
     server.

     <b>info</b><i>_</i><b>open</b>() is automatically called by all other functions to open the
     socket to the server.  It will always attempt to contact the server
     <i>info_retries</i> times before deciding to fail.

     <b>info</b><i>_</i><b>close</b>() forces the socket to be closed.  The socket may yet be
     opened again by <b>info</b><i>_</i><b>open</b>() or any other call.

     <b>info</b><i>_</i><b>fileno</b>() returns the file descriptor associated with the server.

Linux                            Feb 18, 2018                            Linux</pre>