
[Home](https://github.com/AO-SF/ArduinoOS/wiki/Home)

# Optimise Process Speed
Want to reduce boot time, speed up sokoban game so it is more playable on the Arduino itself, and generally speed up execution of user space processes.

* We can have process priorities by changing ``instructionsPerTick`` on process-by-process basis. Can't really increase instructions executed in a tick without breaking the CPU usage statistics logic, so would instead be limiting processes to less than this. Presumably this priority value would be read/changed via syscalls.
* Create a new cmpskip instruction to save instructions?
	* dest reg would not exist (so the result is thrown away), but instead is used to indicate which condition to check, equal to, less than, etc
	* note: skipdist=1 always in this version
* instruction cache worked well, what about a data one?
	* would apply to both RO and RW sections, and would be used whenever user did a load or store (and presumably some syscalls which operate on memory)
	* perhaps we implement in low level procmanprocessramfilewrite function or w/e, and read equiv of course
* think about spi speeds, good to start slow for most devices (say div64), but can probably speed up for sd cards (say div8)
	* potentially switching depending on device using it at that moment
* minifs speed improvements (prompted by minifs mounted from sd card over spi)
	* could be improved by changing various parts (at least 3) of minifs module to read/write larger blocks at a time
		* would use a bit more ram per function call, and cache partially fixes this, but still some overhead
		* what would benefit? - stuff such as getfilename, things which loop over header list, etc
	* seems like we read whole dir index header thing every file in ls loop
		* is this because we mount and unmount all of the time?
		* perhaps do mountfast subsequent times
		* not the issue it seems - must be something else
		* actually might be related to finding the file or such
		* cat'ing a file showed alternate block 0 and block n requests
* optimising asm library routines
	* push8/pop8 could perhaps be added to alu instruction group - currently 3 bytes and 2 instructions
	* perhaps call can benefit from the same len2addr logic as jump
		* so addr might actually fit in set8 not set16
		* can we make a test program for this?
		* will lots of nops
		* so that assembler uses set16 for call setup, rather than set8?
		* even though would fit in 255 if we did use set8, but doesn't because of set16 pushing it to 256
		* very minor benefit in any case

# Hardware Extensions
* SD card support
    * sdInit - size calculation for ver 1.0
	* READ_BL_LEN is at [83:80], block length is calculated as 2^this, so want to just assert this is 9 for 512
	* C_SIZE at [73:62]
	* C_SIZE_MULT at [49:47]
	* memory capacity = BLOCKNR * BLOCK_LEN = BLOCKNR * 512
	* BLOCKNR = (C_SIZE+1) * 2^(C_SIZE_MULT+2)
	* BLOCK_LEN = 2^READ_BL_LEN = 512
    * need new Fat format for mount - handling fat14/16/32 - and use to create actual volume directory: ``mount fat /dev/sd /media/sd``.
* WiFi chip support presumably using SPI bus. Opening a connection would probably be done via a syscall which returns an fd of an open virtual character device file representing the connection, which the process could then read from and write to.
* On Mega we can also map other 3 serials to /dev/ttySx
* Add restart flag to shutdown syscall (or similar). Can we use the watchdog to cause a reset?
* Add support for screens
    * for now make a terminal like driver in kernel and map to say /dev/ttyS1
    * will have to make a different driver to support pixel drawing, which would presumably not actually be used pixel-wise as this will be too slow
* add /dev/random (based on genuine entropy) and then base /dev/urandom on it (and improve PRNG used).
	* for the arduino we have some code somewhere which uses the timer jitter to produce 8bytes/s,
	* in the wrapper we can just read /dev/random in the host (using similar blocking logic as /dev/ttyS0 does with stdin/out).
	* the kernel will need a pool of say 8-32 bytes which it fills at the rate above, 8 bytes/s, until full.
	* Processes can read from this, popping from the front, or blocking if empty (until kernel generates another byte shortly after)
* mounting sd cards is not ideally currently as we only support 'loop' volumes, i.e. with no partition table.
	* master boot record might not be that complicated to parse though
		* signature 0x55 0xAA is the same as FAT
		* then at (decimal):
			* +446 partition entry 1, length 16 bytes
			* +462 partition entry 2, length 16 bytes
			* +478 partition entry 3, length 16 bytes
			* +494 partition entry 4, length 16 bytes
		* need to look at what a partition entry has in, but shouldn't be too bad
	* how will kernel handle this?
	* presumably we can still present raw device as e.g. /dev/sd0
	* but how to handle partitions?
	* kernel could easily look through /dev/sd when mounted to look for partitions, and mount each one at /dev/sd0a, /dev/sd0b, etc, with the correct size and internally stored offset into existing /dev/sd0 file
	* only problem is if partition table is changed by writing to base /dev/sd0 file, then mounted things will be wrong
	* if we do implement this
	* then can mess around having fat16, fat32 and a minifs partition on a single card, this will make testing easier
	* but will certainly need mount to auto-detect format for each partition

# Safety/Security
Want to make sure kernel is stable and cannot be crashed from user space, as well as ensure that user space remains usable even under memory or CPU pressure.

* check for buffer overflows and similar exploits via syscalls and other interfaces
* fork/memory bombs, and any other 'within' user space flaws
* others

# Bugs
* adding e.g. ``/usr/games/rpg`` to ``/usr/games`` (both minifs volumes) succeeds, but is buggy
    * ``cd /usr/games`` then ``ls`` shows just sokoban stuff, but we can do ``cd /usr/games/rpg``, and it has all of the data, also we can not do ``rpg`` from ``/usr/games/rpg``, but we can do ``./rpg``
    * the problem is that we are adding a virtual device as the child of a block device
        * so when we do ``ls /usr/games`` we just ask minifs for children
        * but really need to also loop over devices
        * which we usually do, so must just be some places we don't
    * but wait, we shouldn't really be allowed to add said dirs, perhaps if minifs parent dir is read-only it might work, but still complex
* potential bug?
    * if a process sends a signal to itself, we may modify proc data in execinstruction,
    * then modify it again in sendsignal (saving it),
    * before saving now partially out-dated version again after execinstruction.
    * DJW: without looking at the code a naive fix would be to save the data in execinstruction twice - once before sendsignal, then reload after, before saving again at the end
* problem with readme game image - probably line ending stuff, needs marking as binary file
* bug with certain stack usage pattern?
	* because signal handlers may use the stack at any time, SP must never point to valid data
	* so if some asm code wants to use the stack for local automatic variables
	* it cannot first copy the data into *SP the inc SP, because if a handler ran between if would overwrite the stored data
	* this also applies to using the stack temporarily without even adjusting the pointer
	* say for fputc using *SP without adjusting SP because a syscall shouldn't care
	* what is the solution?
	* one is to adjust code to inc SP first, then copy data
	* and always inc'ing even if just doing a syscall for example, still needs to be safe
	* is there another solution?
	* using atomic push/pop instructions might be safe
	* will have to look at how we use stack, e.g. to store copies of strings, do we copy then inc, or push?

# User Space Improvements
* update user space file utilities to support 32 bit
	* cat
	* cp
	* hash
	* hexdump
	* sh
	* tree
	* truncate
* add text editor - either just sed or similar, or better interactive editor
* add hex editor - for editing config files, writing and modifying executables etc
* update shell - perhaps wait for compiler first and rewite in that lanugage
    * shell needs to support a few more things like piping and redirecting
        * piping test
            * /home/tgbm6.sol: ``sawaawwwwwdddssdddsssaaaaadddddwwwaaassdssaawdsdwddsssaaawsdddwwwaaaasd``
            * shell command:``cat /home/tgbm6.sol | sokoban tgbm6.sok``
    * need to support strings in shell so that we can do e.g. echo "a b c d e f"
    * need to support ifs, variables, loops etc in shell
    * the shell can now use waitpid return status in r0 to implement $$ (shell replaces it in commands, could also add e.g. !! for last command).
* userspace format utility to complement mount would be good
    * e.g. ``format minifscustom /dev/eeprom``
    * which would write 64/128 bytes or so of header needed to setup a minifs volume
    * might want to wait until we decide if we will remove minifsfactor
* finish man pages (sections 2 and 3)
* update factor to use 32 bit numbers (this will need int32print and int32fromstr)
* man page viewer should search if no section given, showing first match, if any
* sokoban game
	* add some event when all goals covered - perhaps print a message but just let user continue/quit
	* could support run-length encoding in sokoban levels. so when loading level, if we find a digit - 2-9 - we can repeat the char after
	* sokoban add move counter
	* sokoban game - would be nice to centre the level in the terminal - will need cursesGetW/H and to store the levels w/h or offset w/e when loading, ready for drawing
        * support suicide signal to end quickly
* add mv - asm program doing same as cp then rm
* So that user space can access more than first 64kb of files, could add new read/write32 syscalls, these would take ptrs to 4 byte addresses. Would also presumably add resize32, getsize32 and others at the same time.

# Dynamic Linking
Dynamic linking would allow pre-compiling libraries and more importantly sharing of the code, rather than duplicating it in each program. We would first have to produce a shared/dynamic library. This would be compiled slightly differently to a standard executable as follows:

* No need to setup stack initially - the program linking against the library and calling it will already have set this up.
* Forbid use of the equivalent to RAM allocations in assembly ('ab'/'aw'), so no variables can be put into RAM, except via the stack pointer.
* Must not have a 'main' function (in assembly this is not an issue anyway).
* The first two magic bytes should probably be slightly different to indicate not a standard standalone executable.
* A header should be prepended to the compiled output giving a list of all function offsets (their 0-based address, equivalently their offset in the .so file being generated). This header will probably not include strings of function names, but just be an implicit list (ordered perhaps by function name alphabetically).
* Any jumps or load/stores to symbols within the library need to be relative to the current instruction pointer (so e.g. jumping to IP+=x rather than fixed addr). Other pointers such as those passed to the lib do not need to be relative.
* The assembler would presumably be passed a flag to indicate code should be compiled into a shared library.

Compiling programs using shared libraries would also need some special logic:

* To load a dynamic library, programs would call a dlopen-like syscall. This returns the offset - pointing into our own progmem address space - that the library is 'loaded' at (this is only a virtual load, no copying is nor can be done), noting this as the offset for that library (storing this in RAM somewhere for use later).
* When calling a function in a dynamic library, we lookup the offset stored when we loaded the lib. That is used to read the header at the start of the lib's progmem data for the function we want to call. Adding the offset and the header value together gives us the address to jump to (or equivalently the address to load if a db/dw type symbol).

The kernel will also need updating to support this as follows:

* Loading a dynamic library will be done via a dlopen-like system call, with the process passing a path to the .so file to load. The kernel would lookup the .so size and find which region to allocate to in the process' progmem region, failing if no space (this will be in first 32kb, in whatever is spare after main program and other dynamic libraries currently loaded). We will then need to open SOPATH etc, storing the fd and noting the region we have allocated. We return the offset to the calling process so they can actually access the psuedo-loaded data.
* All reads to the progmem region need checking to see whether they refer to the original program, a dynamic library, or out of range. If refers to a dynamic library need to subtract library offset from given address and read from there in the .so file (which will be open constantly much like the proc data and ram FDs).
* Kernel just needs an array per process of loaded libs, with offset and fd. Offset is 16 bit, fd 8, so looking at 3-4 bytes per entry. Should be fine to allow say 8 at max using 32 bytes of procdata. If a process is the first/last to use a given library (by looping over others to check), then open/close it as needed. Can consider choose offset as a multiple of 256 so only needs single byte to store, making 2 bytes per entry and 16 total.

Other considerations:
* need to make all user space lib functions reentrant, so no global vars etc - but assembler in shared object mode should detect this
* how will user space code work if we wanted stdlib?
    * don't want average user to have to dlopen(stdstr), strlen=dlget() etc, just want strlen()
    * so stdlib will need a init function which does dlopen then functors can be read as needed then cached
    * seems very slow and/or memory intensive depending on caching or not
    * not ideal, perhaps better way?

.....
for 'better way':
what if header at start of .so files wasn't just a list of offsets,
but a series of trampolines, so relative jumps basically. This way .....

actually, crux of idea is to rewrite jumps at run time based on offset of loaded .so
so to make this easier would help to have a trampoline somewhere,
so that e.g. all strlen calls go via strlenTrampoline which is simply a relative jump (so rS=x,r7+=rS or r7+=x etc).
this way only have one address/place to replace for each function.
but where to put these trampolines so kernel can replace them?
could be at the very end of the exec data, so kernel works backwards from end to parse.
wait but how does kernel even know what .so's to load? this is where dlopoen would have came in


.....
as a note, it would be fairly simple if when assembling code the .so file(s) already existed, and were 'fixed'
both in content and and order of all .so's. this way we can predict where kernel will load libraries, and thus what the offsets are for jumps, without having to do anything at run time, or have any indirection at all. still not obvious how we get label/define/const symbols from a .so though, probably need source as well which is more complicated


# Pin Watcher Branch
summary:
* add a /dev/pinXhist virtual device file with a single byte associated to it
	* this byte stores current state of pin, and how many changes not yet read in remaining 7 bits
* internally kernel will map all changes to a single interrupt
	* for each pin,
	* it will be able to compare current state to that stored at 'head' of associated history byte
	* can then flip state bit and inc 7 bit counter (if space)
* then can add a user space utility perhaps to watch a pin
	* just continously read from file, monitoring for and printing changes
	* close file if killed

actually, perhaps registering does make sense, then kernel keeps bitset of pins being watched

or rather use one of 7 bits for counter reducing counter max to 63

should use less memory on the whole,

and not that much more awkward


# Other
* int32 asm lib improvements
	* factor32 - i.e. allow factoring numbers larger than 2^16
		even make default if not too slow
	* cat32, echo32 and others?
		but only if they make sense
		even make these default if not too slow
	* /lib/std/int32 source code dir we auto create is almost at 16k limit
		* perhaps just don't include, no way around this?
		* unless we can make a new 32 bit version of minifs?
		* though progmem region only has 256kb anyway so can't go that much more above 16kb often
	* can easily-ish add int32mul32
		* by simply doing (aL*bH+aH*bL)<<16 + (aL*bL)
		* where each multiplication is 16 by 16 bit using our existing function
	* int32set32
	* we could use memmove as below?
	* work out if actually faster/smaller
	* code
	    * mov r2 r1
	    * mov r1 r0
	    * mov r0 SyscallIdMemmove
	    * mov r3 4 ; 32 bits = 4 bytes
	    * syscall
	    * ret
* int32div32 speedup
	* this is by far the most important speed up currently, will help with printing in decimal
	* want to shift divisor left until either msb is 1, or until first 1 bit matches numerator
		can then attempt to subtract, then shift left, etc repeat
		shifting result counter left by one each iteration or similar
* emulator improvements/features
	* BytecodeSyscallIdGetPidState syscall for own pid
	* BytecodeSyscallIdGetAllCpuCounts can be done for init and own process
	* BytecodeSyscallIdSignal to allow signalling own process at least
		would want BytecodeSyscallIdRegisterSignalHandler as well
	* BytecodeSyscallIdTryReadByte syscall for stdin
	* BytecodeSyscallIdTimeMonotonic
	* BytecodeSyscallIdShutdown could basically kill the kernel
* minifsfactor makes no sense applied to file sizes?
    * with only 1 extra byte we could store as 16 bit like length
    * and spare padding we have to add to most for factor 64 is clearly way more than 1 byte
    * wait - factor is also used for offset in initial header
        * doubling this is costly, but only for small volumes, header would be 128 bytes instead, only really a problem for e.g. /tmp or /etc
        * just do it for now, make total size 16 bit passed in
        * and get rid of factor completely, everywhere
* disassembler: if we find 'rX=rY|rY' then just show rX=rY (same for rY&rY), with original in brackets afterwards
* disassembler: if we find 'set r7 constant' then insert a programatically generated label at the address specified by constant, and show instead 'jmp LABEL'. Can also do other things:
	* add newline and avoid printing addr etc
	* name labels based on addr
	* show original instruction in brackets after
	* so for example:
		```
			Addr Instruction Description
			0000  DD0000=... r5=0
			0003  DE0001=... r6=1

			                 label0006:                !!! 1st auto-generated label
			0006  D80539=..9 r0=1337
			0009    EC6D=.m  r1=r5|r5
			000B      C0=.   nop
			000C      C1=.   syscall
			000D  DB9C40=..@ r3=40000
			0010    F2EB=..  r3=cmp(r5, r3)
			0012    F8E0=..  skip4 r3 (LessThan)
			0014  DF0022=.." jmp label0022 (r7=34)     !!! this tells us to insert a label at 0x0022
			0017    E52E=..  r4=r5+r6
			0019    ED76=.v  r5=r6|r6
			001B      C0=.   nop
			001C    EDA4=..  r6=r4|r4
			001E      C0=.   nop
			001F  DF0006=... jmp label0006 (r7=6)      !!! this tells us to insert a label at 0x0006

			                 label0022:                !!! 2nd auto-generated label
			0022  D80002=... r0=2
			0025  D90000=... r1=0
			0028      C1=.   syscall
			[insert the newlines also]
		```
* assembler: could now allow constants in alu ops via scratch register, e.g. in fib.s we do: ``mov r2 '0'; add r3 r3 r2``, instead we could do: ``add r3 r3 '0'``, which would get translated to: ``mov S 48; add r3 r3 S``.
* assembler: support trailing backslash to join lines (will be used in rpg tiles.s)
* assembler: warn in assembler if any symbols unused - this will probably need a flag or a set of flags for which warnings are generated
* assembler: new 'noipreg' instruction/directive:
	* look for noipreg and set flag
	* if flag set, look for e.g. alu or load op using r7 as dest
	* then add a thing to mark lines as needed or not, and at first just debug this in the verbose output, but still generate the lines, and see if the output is sensible
	* once this works we can strip out unreachable lines before we gen machine code, then try including whole libraries for example, perhaps even whole of stdlib as one thing, hoping most is stripped out
* assembler can replace ``add rX rX y`` with ``incY rX``, if Y is 6 bits or less
	* do this after putting symbol labels in?
	* actually needs to recalc as it does etc, but can look for constants initially
* change emulator --slow argument to a --delay or similar, which is delay between instructions, defaults to 0. This way can choose better speeds. Perhaps slightly better would be a way to set explicit instructions/second, so setting total cycle time, rather than delay between instructions.
* Want a way to redirect kernel logging to another file (with e.g. ``/dev/null`` as an option).
	* How will this be done from user space?
		* suppose we run a utility 'klog' as say 'klog /dev/null'
		* this tries to open the given file, and if it suceeds it can then use a syscall to update stored log fd
		* this sort of works nicely, but tricky in reality as to use an fd and kernelfswriteoffset, we need to keep track of offset, or rather add an append function, which also needs to resize file as we add to it.
* shutdown syscall could take timeout in ms or cs or ds or s, with a value to cancel existing, and a way to get existing. Then make default for the shutdown utility to be 30s or so, and print how to cancel. Also provide way to just 'shutdown now'.
* better timing resolution
	* we already  have timemonotonic syscall, returning time since boot in seconds, allowing 65536s=1092m=18h
	*  internally however we have time in ms, so could add something to get remaining number of ms past the last second
	* or perhaps better would be to return whole time in ms as 32 bits at once
	* so add a new syscall for this
		* could use two registers to return result, but a bit hacker
		* or better might be that the user passes a ptr to a struct to hold two 16 bit parts
			* this would match int32.s library format preferably
	* with 32 bits at ms precision we have: 2^32ms > 1000 hours > 49 days
	* can eventually then update userspace time and uptime utilities
* want to add automatic tests
	* create new tests dir
	* want to try to automate with e.g. git pre-commit hooks, or github PR stuff
	* what tests can we run?
		* emulator should be able to help here
		* echo arg1 arg2 - works well and easy to verify
		* fib and factor also work fine
	* could consider assembling test files as well, so all is contained in tests dir, or just use these as additional ones.
* could blink note time before changing pin state, and use this+1000 to determine how long to sleep, rather than 1000 every time
	* will make more reliable rate of blinking regardless of code speed
	* will need high resolution clock syscall first
* Could save 2-4 bytes in KernelFsDevice struct by having single functor which takes a type argument to determine if it is being called as canread, read or write. Will add up to 256-512 bytes saved overall, but is quite hacky.
* want to change to SPOR, use logo for org
* change readme slightly
	* change guides and documentation section
		* add more text, mention that compiling and usage instructions are there also
		* that way can remove a lot of redundant information
	* can also give better overview of kernel
		* mention heavily monolithic (to leverage better performance)
		* mention uses might include data logger application, using sensors via pins, sd card to store data, and wifi to share data
* kernel logging on pc can use stderr - this way users can separate if they want to quite easily, but by default you see all
* add lsof to wiki list of user space utilities - maybe this should just point to man directory to save having to update multiple places?
* SdCard struct: can combine type and addressMode fields into single 8 bit one?
* ProcManProcess struct can probably squeeze state byte into other fields, as probably only needs a few bits (only 5 states so far, so 3 bits is enough)
* assembler could support label values in const/defines
	* but currently this is written once?
	* or rather than data for it is created once when the 'define' statement is processed
	* then later in machinecodegen we simply repeatedly copy this 'cached' data
	* but instead we now want to re-create data based on things like labels
	* only problem is this messes up optimisation where we squash arrays together if common parts shared
	* might be worth measuring how much this even saves - seems 'non-asmy' to not implement as programmer has written
* procman: "Forbid mode changes from user space to SPI device pins (even if associated device has type HwDeviceTypeRaw)." - ..... bit about raw might be wrong
* assembler - want \ continuation character for chess posArrayStartPos ideally, but how to implement?
	* perhaps in assemblerProgramPreprocess we modify?
	* hard to get line info back from error messages either way
	* given this info is only stored per instruction
* assembler - want to support const symbols in defines for posArrayStartPos ideally, but how to implement?
* assembler - error out if bad string constant in defines, something like this anyway just assembled silently
* emulator should act as kernel and arduino do regarding echo and tryreadbyte - seems to affect games like chess
* assembler verbose output
	* no point showing const defines?
		* and potentially labels etc as well,
		* i.e. hide 0 length instructions
		* but some are useful
		* perhaps only show stuff that is used?
		* e.g. if a const symbol is never referenced, or a label never mov'd/jumped, dont show
		* add an option for this
	* make path more friendly
		* so base on calling dir probably
		* only giving full if needed cause above or something
	* less indentation - simply no need and forces off RHS of screen
* add wiki guide on debugging and profiling
	* with this change, may want to flesh out 'writing user space programs' into its own section
	* debugging
		* running under emulator with various info flags
		* turn on info logging level
		* using 'debuginterrupt' instruction to check program flow
		* if really stuck can try disassembling to verify assembled correctly
	* profiling
		* time utility
		* emulator instruction counts
		* adding 'breakpoints' (or debuginterrupts? perhaps) and using kernel logs timings
		* using pc version to generate profile files, then using asm --verbose combined with disasm asd profile.asd
* might be worth updating sd card reader tutorial to use device slot 0
	* [which means updating wiring image in particular]
	* or perhaps even reversing direction of slot numbering
	* so slot 0 uses 48+49, slot 1 uses 46+47, slot 2 uses 44+45 etc
	* this way future expansions don't cause issues
* getpin and setpin appear to change pins mode
	but need to e.g. set input pin high to enable pullup
	so also add get/setpinmode utilities and remove this 'feature' from get/setpinstate (renaming them)
* pinsValidArray:
	* can move this to progmem on arduino
	* seems like a reasonable saving considering single array
	* can also 'rephrase' this array as having 12 bytes
	* one byte per group, then fits better with existing 3 arrays
	* (which it may be possible to combine as well with a struct)
	* with above idea in mind, becomes pinsGroupData that we want to store in progmem
