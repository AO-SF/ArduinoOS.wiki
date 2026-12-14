[Home](https://github.com/AO-SF/ArduinoOS/wiki/Home)

# System Call Overview
System calls - or syscalls - are an API for user space processes to do operations which would normally require them to be running in kernel space, such as accessing hardware and managing processes.

They are invoked using a special instruction, and use register ``r0`` to indicate which syscall to run. Arguments are generally then passed via subsequent registers.

As we have a large 16 bit range to assign to functions, they are split into categories, with up to 256 allowed per category.

Any syscall taking a path accepts a relative path, which is resolved against the process's working directory. Paths must fit in 64 bytes (including the terminator) once made absolute, otherwise the syscall fails.

# List of System Calls

|Category  | N | name   | r0 | r1 | r2 | r3 | r4 | Description |
|----------|---|--------|----|----|----|----|----|-------------|
|        0 | 0 | exit   |  0 | status | | | | exit current process with given status |
|        0 | 1 | getpid |  1 |    |    |    |    | get current process id and store it into r0 |
|        0 | 2 | argc   |  2 |    |    |    |    | returns argc in r0 |
|        0 | 3 | argvn  |  3 |  n |    |    |    | puts pointer to argv[n] into r0 (or 0 if n>=argc) |
|        0 | 4 | fork   |  4 |    |    |    |    | fork current process. on success the parent's r0 register contains the child PID, while the child's r0 register contains 0 (file descriptors remain open in child with their reference count incremented). on failure ProcManPidMax is returned |
|        0 | 5 | exec   |   5 | argc | argv | searchflag | | change current process image to that at the given path, which is the first argument in the argv list (which is simply a list of null-terminated arguments one after another). on success does not return. if searchFlag is 0 then path is literal, but if 1 then kernel first searches PATH directories, before finally making the path absolute based on pwd and trying that |
|        0 | 6 | waitpid | 6 | pid | timeout |    |    | waits until the given pid has been killed (if pid does not exist to begin with, returns immediately. if the process still exists after timeout seconds, returns anyway (unless timeout=0, in which case timeout is infinite) |
|        0 | 7 | getpidpath | 7 | pid | buf |   |    | fills buf with path pid is executing, returns 1/0 in r0 based on whether process exists |
|        0 | 8 | getpidstate | 8 | pid | buf |   |    | fills buf with state of pid as a str, returns 1/0 in r0 based on whether process exists |
|        0 | 9 | getallcpucounts | 9 | buf | |    |     | TODO: document |
|        0 | 10 | kill | 10 | pid | |    |     | kill process with given id |
|        0 | 11 | getpidram | 11 | pid | |    |     | returns size of ram used by process with given pid |
|        0 | 12 | signal | 12 | pid | signalid | | | send given signal to given process |
|        0 | 13 | getpidfdn | 13 | pid | localFd | | | Returns in r0 the global fd represented by the local fd open by process with given pid. Returns invalid fd if no such process or bad local fd value. Global fds should not be passed to calls such as read32 which expect a local fd, but only to calls such as getpathglobal |
|        0 | 14 | exec2   |   14 | start | count | | | acts like `exec` syscall but uses args of calling process to create new process. so if the original program was called as `watch 2 dht22read 1` then with start=2 and count=2 this call would start a program as `dht22read 1` |
|        1 | 0 | read  | 256 | fd | offset | data | len | number of bytes read stored into r0 (see read32 for handling files larger than 64kb) |
|        1 | 1 | write | 257 | fd | offset | data | len | number of bytes written stored into r0 (see write32 for handling files larger than 64kb) |
|        1 | 2 | open   | 258 | path | mode |    |    | where mode is 1 for read only, 2 for write only or 3 for read and write, optionally plus 4 (append, with a writable mode: every write goes at the end of the file, growing it, whatever offset is given - used by the shell's `>` redirection). fd stored in r0, returns 0 on failure |
|        1 | 3 | close   | 259 | fd | |    |    | closes given fd |
|        1 | 4|dirgetchildn| 260 | fd | n | pathBuf |    | takes fd representing a directory and fills childN's (full absolute) path into given buffer. sets r0=1 on success, 0 on failure |
|        1 | 5|getpath| 261 | fd | pathBuf |    | | takes fd and fills (full absolute) path into given buffer. sets r0=1 on success, 0 on failure |
|        1 | 6 | resizefile | 262 | path | newSize | | | resize given file, with boolean result stored back into r0. if path does not exist, we attempt to create it also (see `resizefile32` for handling files larger than 64kb) |
|        1 | 7 | getfilelen | 263 | path |      |  | | puts size into r0 (0 if file does not exist, or is a directory,  returns at most 65535 - see `getfilelen32` for handling files larger than 64kb) |
|        1 | 8 | tryreadbyte | 264 | fd | |   |    | attempts to read a byte from the given fd, returning 256 on failure. if no input waiting, returning immediately (unlike standard read syscall) |
|        1 | 9 | isdir | 265 | pathBuf | |   |    | is the given path a directory? returns boolean result in r0 |
|        1 |10 | fileexists | 266 | pathBuf | |   |    | does the given path exist? returns boolean result in r0 |
|        1 |11 | delete | 267 | pathBuf | |   |    | fails if non-empty dir, among other results. returns boolean result in r0 |
|        1 | 12 | read32  | 268 | fd | offsetPtr | data | len | version of `read` where `offset` is a pointer to a 32 bit value, allowing handling of files larger than 64kb. Note however that `len` is still 16 bit as `data` points into process memory which cannot exceed 64kb anyway. Number of bytes read stored into r0 (also only needs to be 16 bit due to 16 bit len) |
|        1 | 13 | write32 | 269 | fd | offsetPtr | data | len | 32 bit version of `write` - see `read32` for details. number of bytes written stored into r0 (16 bit due to 16 bit len) |
|        1 | 14 | resizefile32 | 270 | path | newSizePtr | | | 32 bit version of `resizefile`. resize given file, with boolean result stored back into r0. `newSizePtr` is a pointer to a 32 bit value. if path does not exist, we attempt to create it also |
|        1 | 15 | getfilelen32 | 271 | path | destPtr |  | | 32 bit version of `getfilelen`. puts 32 bit size into destPtr (0 if file does not exist, or is a directory) |
|        1 | 16 | append | 272 | path | data | dataLen | | Resizes given path to be dataLen bytes larger, then writes given data into new space. |
|        1 | 17 | flush | 273 | path |  |  | | Ensures any unwritten changes to the file/directory at the given path are flushed to disk. Returns 1/0 in r0 for success/failure.
|        1 | 18 | trywritebyte | 274 | fd | value |   |    | attempts to write given byte to the given fd, returning whether successful. if no space available, returns immediately (unlike standard write syscall) |
|        1 | 19|getpathglobal| 275 | globalfd | pathBuf |    | | takes global fd and fills (full absolute) path into given buffer. sets r0=1 on success, 0 on failure |
|        1 | 20 | openat | 276 | dirfd | path | mode | | as `open`, but a relative path is resolved against the open directory `dirfd` instead of the working directory (absolute paths ignore `dirfd`). fd stored in r0, returns 0 on failure |
|        1 | 21 | mkdir | 277 | path | | | | create an empty directory (FAT volumes only, 8.3 names). returns 1/0 in r0 for success/failure |
|        1 | 22 | readline | 278 | fd | offsetPtr | buf | len | reads up to and including the first newline (or len-1 bytes, or to the end of the file) into buf, always null-terminating it. `offsetPtr` points to a 32 bit offset, which is not updated. For character devices (e.g. pipes) the offset is ignored and it waits part way through a line until the rest arrives. Returns number of bytes read in r0. Used by the `fgets`/`fgets32` library functions |
|        1 | 23 | rename | 279 | oldPath | newPath | | | moves a file within its volume without copying it (one MiniFs volume, or one FAT volume where directories can be moved too, 8.3 names). fails if newPath exists, is within oldPath, or anything at or below oldPath is open. returns 1/0 in r0 for success/failure |
|        1 | 24 | getvolumen | 280 | n | buf | | | writes the mount point of the nth MiniFs/FAT volume into buf (PathMax bytes). returns 0 in r0 if there is no such volume, 1 if read-only, 2 if writable |
|        1 | 25 | getvolumespace | 281 | path | buf | | | writes the total size and free space in bytes (two 32 bit values) of the volume containing path into buf. returns 1/0 in r0 for success/failure. slow for large FAT volumes (reads the whole FAT) |
|        2 | 2 | envgetpwd | 514 |  | |    |    | places pointer to pwd into r0 |
|        2 | 3 | envsetpwd | 515 | pathBuf | |    |    | sets pwd from given pathBuf, pathBuf must be kept around until envsetpwd is called a further time (with a different buffer) |
|        2 | 4 | envgetpath| 516 |  | |    |    | places pointer to PATH into r0 |
|        2 | 5 | envsetpath| 517 | pathBuf | |    |    | sets PATH from given pathBuf, pathBuf must be kept around until envsetpath is called a further time (with a different buffer) |
|        3 | 0 |timemonotonic16s|768|  | |    |    | returns time in seconds since boot in r0 as explicit 16 bit value. overflows roughly every 18 hours) |
|        3 | 1 |timemonotonic16ms|769|  | |    |    | returns time in milliseconds since boot in r0 as explicit 16 bit value. overflows roughly every 66s) |
|        3 | 2 |timemonotonic32s|770| destPtr | |    |    | places time in seconds since boot as a 32 bit value into memory at destPtr. overflows roughly every 136 years) |
|        3 | 3 |timemonotonic32ms|771| destPtr | |    |    | places time in milliseconds since boot as a 32 bit value into memory at destPtr. overflows roughly every 50 days) |
|        3 | 4 |timereal32s|772| destPtr | |    |    | places time in seconds since 1st Jan 1970 as a 32 bit value into memory at destPtr. overflows in the year 2106) |
|        3 | 5 |timetodate32s|773| destDatePtr | srcTimePtr |    |    | takes pointer to 32 bit time in seconds since epoch, and decompose into year/month/day etc, placing result into user space date struct pointed to by dest |
|        4 | 0 |registersighandler|1024| signal id | handler addr ||| registers addr as handler for specified signal. if addr is 0 then clears set handler. addr should be less than 256 |
|        5 | 0 |shutdown|1280| | ||| shutdown (busy halts on arduino) |
|        5 | 1 |mount|1281|type|devicepath|dirpath|| mount given device, of the given format/type, at dirpath. returns boolean success result in r0 |
|        5 | 2 |unmount|1282|dirpath|||| unmount |
|        5 | 3 |ioctl|1283|fd|commandid|data1|| ioctl |
|        5 | 4 |getloglevel|1284| | | | | Result placed into r0. 0 - all, 1 - warnings + errors, 2 - errors, 3 - none. |
|        5 | 5 |setloglevel|1285| level | | | | See getloglevel syscall for more info on level passed in r1 |
|        5 | 6 |pipeopen|1286| readFdPtr | writeFdPtr | | | Returns 1/0 in r0 for success/failure. Updates the byte pointed to by each of the given pointers with the pipe fds. Use the standard close syscall to close said fds (and delete the pipe) |
|        5 | 7 |remount|1287|type|devicepath|dirpath|| acts as atomic unmonut and mount to the same dirpath. returns boolean success result in r0 |
|        6 | 0 |strchr|1536|str|c||| strchr |
|        6 | 1 |strchrnul|1537|str|c||| like strchr but if ``c`` is not found then returns a pointer to the null-terminator of ``str`` |
|        6 | 2 |memmove|1538|dest|src|size|| memmove |
|        6 | 3 |memcmp|1539|p1|p2|size|| memcmp |
|        6 | 4 |strrchr|1540|str|c||| strrchr (returns NULL pointer on failure) |
|        6 | 5 |strcmp|1541|p1|p2||| strcmp
|        6 | 6 |memchr|1542|addr|c|size|| memchr (returns NULL pointer on failure)
|        6 | 7 |strreplace|1543|haystack|needle|replace|| replace all instances of needle in haystack with replace (length of replace should not exceed length of needle). returns 1 if any changes were made, 0 otherwise
|        6 | 8 |pathnormalise|1544|path|||| simplifies given path (such as changing '/./' into '/')
|        7 | 0 |hwdeviceregister|1792|id|type||| Register a new HW device, returns 1/0 in r0 for success/failure. id in range [0,3], type one of: 1 - raw user space access, 2 - sd card reader, 3 - DHT22 sensor. |
|        7 | 1 |hwdevicederegister|1793|id|||| Deregister an HW device. |
|        7 | 2 |hwdevicegettype|1794|id|||| Get type of HW device in slot given by id. Returns 0 if unused. |
|        7 | 3 |hwdevicesdcardreadermount|1795|id|mountPoint||| Attempt to mount an SD card attached to the given HW device (which must be registered as an SD card reader). Returns 1/0 for success/failure in r0. |
|        7 | 4 |hwdevicesdcardreaderunmount|1796|id|||| Unmounts a previously mounted SD card. |
|        7 | 5 |hwdevicedht22gettemperature|1797|id|||| Returns last read temperature value multiplied by 10 as an integer (signed 16 bit). |
|        7 | 6 |hwdevicedht22gethumidity|1798|id|||| Returns last read humidity percentage multiplied by 10 as an integer (unsigned 16 bit). |
|        7 | 7 |hwdevicekeypadmount|1799|id|mountPoint||| Attempt to mount a keypad attached to the given HW device (which must be registered as a keypad). Returns 1/0 for success/failure in r0. |
|        7 | 8 |hwdevicekeypadunmount|1800|id|||| Unmounts a previously mounted keypad. |
|        7 | 9 |hwdevicewinc1500connect|1801|id|ssid|password|| Asks an ATWINC1500 WiFi module to join a network (password 0 for an open network), returning 1 if the request was sent. Follow progress with `hwdevicewinc1500getstatus`. |
|        7 | 10 |hwdevicewinc1500disconnect|1802|id|||| Leaves the current network, returns 1 on success. |
|        7 | 11 |hwdevicewinc1500getstatus|1803|id|||| Returns the state in the low byte (0 disconnected, 1 connecting, 2 connected waiting for IP address, 3 connected with IP address) and the reason the last connection failed in the high byte (1 network not found, 2 could not join, 3 wrong password, 4 could not associate). |
|        7 | 12 |hwdevicewinc1500getipaddr|1804|id|buf||| Writes the 4 byte IP address into buf, returns 1 on success. |
|        7 | 13 |hwdevicewinc1500tcpopen|1805|id|host|port|| Starts a TCP connection to host (a name or IP address) and port, returning N for the character device file `/dev/tcpN` which is read/written to receive/send, or 65535 on failure. |
|        7 | 14 |hwdevicewinc1500socketclose|1806|id|N||| Closes a socket (connection, UDP or listening) and removes its file, returns 1 on success. |
|        7 | 15 |hwdevicewinc1500socketgetstatus|1807|id|N||| Returns the state in the low byte (1 looking up host, 2-3 connecting, 4 connected, 5 closed) and a signed error in the high byte (0 normal close, including by the other end, -1 host not found, -12 refused, -13 timed out). |
|        7 | 16 |hwdevicewinc1500udpopen|1808|id|host|port|| As tcpopen, but opens a UDP socket as `/dev/udpN`: each write is sent as one datagram, reads give received datagrams' data in turn. |
|        7 | 17 |hwdevicewinc1500pingstart|1809|id|host||| Sends one ping (ICMP echo) to host, replacing any previous ping. Returns 1 on success. |
|        7 | 18 |hwdevicewinc1500pinggetstatus|1810|id|buf||| Returns state in the low byte (0 idle, 1 looking up host, 2 waiting, 3 done) and result in the high byte (0 reply, 1 unreachable, 2 timed out, 255 host not found), writing the IP address and 16 bit round trip time in ms (6 bytes) into buf. |
|        7 | 19 |hwdevicewinc1500getrssi|1811|id|||| Returns the signal strength of the joined network in dBm (negative, e.g. -60), or 0 if unknown. |
|        7 | 20 |hwdevicewinc1500tcplisten|1812|id|port||| Listens for TCP connections on port, returning N for `/dev/tcpN` (or 65535 on failure). Each read of that file waits for a connection and gives one byte: the number M of the connection's file `/dev/tcpM`, to be closed with socketclose when done. |
|        8 | 0 |int32add16|2048|a|b| || a+=b (b is 16 bit constant)
|        8 | 1 |int32add32|2049|a|b| || a+=b
|        8 | 2 |int32sub16|2050|a|b| || a-=b (b is 16 bit constant)
|        8 | 3 |int32sub32|2051|a|b| || a-=b
|        8 | 4 |int32mul16|2052|a|b| || a*=b (b is 16 bit constant)
|        8 | 5 |int32mul32|2053|a|b| || a*=b
|        8 | 6 |int32div16|2054|a|b| || a/=b, returns 16 bit remainder in r0 (b is 16 bit constant)
|        8 | 7 |int32div32|2055|a|b|r|| a/=b, r is 32 bit ptr which is set to 32 bit remainder
|        8 | 8 |int32shl  |2056|a|b| || a<<=b (b is 16 bit constant)
|        8 | 9 |int32shr  |2057|a|b| || a>>=b (b is 16 bit constant)
