[Back](https://github.com/AO-SF/ArduinoOS/wiki/Home)

# FIXMEs
* adding e.g. /usr/games/rpg to /usr/games (both minifs volumes) succeeds, but is buggy
    * cd to /usr/games and ls shows just sokoban stuff, but we can cd to /usr/games/rpg, and it has all of the data, also we can not do 'rpg' from /usr/games/rpg,, but we can do ./rpg
    * because we are adding a virtual device as the child of a block device
        * so when we do ls /usr/games we just ask minifs for children
        * but really need to also loop over devices
        * which we usually do, so must just be some places we don't
    * but wait, we shouldn't really be allowed to add said dirs, perhaps if minifs parent dir is read-only it might work, but still complex
* potential bug? if e.g. a process sends a signal to itself, we may modify proc data in execinstruction, then again in sendsignal (saving it), before saving now partially out-dated version again after execinstruction

# TODOs
* add userpsace text editor - either just sed or similar, or better interactive editor
* add userpsace hex editor - for inspecting and editing config files, reading, writing and modifying executables etc
* rename binaries to e.g. aosasm, aosemu, aoskernel, aosdisasm and think about installing them, and the asm libs perhaps (using -I flag to assember).
    * change existing ``make install`` to ``make upload`` also
* can move several arrays to progmem
    * procman - getpidstate strings
    * pin.c arrays - see http://garretlab.web.fc2.com/en/arduino/inside/arduino/Arduino.h/portInputRegister.html for partial example
    * others?
* analogue pins need thought regarding non-boolean read/writes, although they aren't even mapped to dev files yet so no hurry
    * initially can presumably just use 8 bit (rather than full 10 bit) crude version, taking single byte given on write, or giving byte when reading
    * later may want to change to 10 bit with 2 byte values
* if shell gets an interrupt
    * instead of immediately killing child, perhaps send it a suicide signal and wait up to 3s before forcibly killing
    * this way e.g. blinkfast can close fd, and sokoban can reset terminal (not that is has a suicide handler yet)
    * potentially related: suppose shell went into 'waiting for child to suicide' mode by setting a global flag
        * that way further interrupt signals would check flag and abort
        * problem is race conditions - there is a gap between checking and setting the flag
        * so would need something like an exchange instruction, would take a memory addr, then a des/src reg
        * then handlers would do: exchange globalfagaddr r0
            * then if r0 is 1, indicating used to be 1 anyway, then we can ret - already in progress
            * when leaving this 'critical section', we can just set flag to 0 normally
        * can make into a thread library with a lock primitive:
            ```
            label lockwait ; r0=lock, busy-waits on lock
            push16 r0
            label lockwaitloopstart
            pop16 r0
            push16 r0
            call lockwaittry
            cmp r0 r0 r0
            skipneqz r0
            jmp lockwaitloopstart
            pop16 r0 ; restore stack
            ret

            label lockwaittry ; r0=lock, returns boolean result in r0
            ; swap 1 into lock to either take or preserve taken status
            mov r1 1
            xchg r0 r1
            ; if lock was free, xchg returns 0, if lock was taken, xchg returns 1,
            ; so xor to invert the result ready to return
            mov r0 1
            xor r0 r1 r0
            ret

            label lockpost ; r0=lock
            ; simply clear lock to 0 in standard way
            mov r1 0
            store8 r0 r1

            ret
            ```
* general stack/ram ideas:
    * idea of some kind of protection 'water line' barrier makes sense, can then check repeatedly for this being overwritten (in ms timer interrupt for example). can also check SP against some fixed limit
    * looks like heap (malloc) grows upwwars in memory, while the stack moves downwards
* procmandata struct is 33 bytes, too large
   * annoying but necessary, and signals array will probably only grow. unless they can be stored in some kind of header table in the exectable itself perhaps, will save 4 bytes
    * so registering syscall does not exist. instead send looks through first few bytes of exec to see if handler entry set to a valid ptr. easy for SendSignal() to read nth byte of progmem to look for addr
    * bytecode change:
        * currently first 2 bytes are 'GG', which do nothing, so would need a jump after this, to end of header, followed by header data itself - currently 4* 8 bit pointers (might as well just make 16 bit and have no restriction)
        * assembler would be generating this. so there would perhaps be a signalhandler keyword, taking signal id then label to jump to
* kernel could also format etc like it does home if it does not seem to exist - won't have startup or shutdown but this is fine
* minifsfactor makes no sense applied to file sizes?
    * with only 1 extra byte we could store as 16 bit like length
    * and spare padding we have to add to most for factor 64 is clearly way more than 1 byte
    * wait - factor is also used for offset in initial header
        * doubling this is costly, but only for small volumes, header would be 128 bytes instead, only really a problem for e.g. /tmp or /etc
        * just do it for now, make total size 16 bit passed in
        * and get rid of factor completely, everywhere
* update shell - perhaps wait for compiler first and rewite in that lanugage
    * shell needs to support a few more things like piping and redirecting
        * piping test
            * /home/tgbm6.sol: ``sawaawwwwwdddssdddsssaaaaadddddwwwaaassdssaawdsdwddsssaaawsdddwwwaaaasd``
            * shell command:``cat /home/tgbm6.sol | sokoban tgbm6.sok``
    * need to support strings in shell so that we can do e.g. echo "a b c d e f" without running out of arguments
    * need to support ifs, variables, loops etc in shell
    * the shell can now use waitpid return status in r0 to implement $$ (shell replaces it in commands, could also add e.g. !! for last command).
* add suicide handler to blink, blinkfast and burn to exit immediately
* finish man pages (sections 2 and 3)
* update factor and fib to use 32 bit numbers (this will need int32print and int32fromstr)
* use colours in utilities such as the shell, ls etc (via curses lib)
* man page viewer should search if no section given
* add kernelfs block device format to handle sd cards. one issue is that the sd card partition may be say 1gb, but our 16 bit file offsets only allow for 64kb, and so individual files cannot be larger than this (but the card could contain many of these 64kb files). Perhaps what we can do for now is to increase the type width of the totalsize field used for block devices up to 32 bit (but still keep individual files limited to 16 bits)
* on mega we can also map other 3 serials to /dev/ttySx

# Features
* add screen: MISO is 50, MOSI is 51, SCK is 52 and SS is usually 53. for now make a terminal like driver in kernel and map to /dev/ttyS1/5 or w/e
* sokoban
	* add some event when all goals covered - perhaps print a message but just let user continue/quit
	* could support run-length encoding in sokoban levels. so when loading level, if we find a digit - 2-9 - we can repeat the char after
	* sokoban add move counter
	* sokoban game - would be nice to centre the level in the terminal - will need cursesGetW/H and to store the levels w/h or offset w/e when loading, ready for drawing
* add support for wifi chips on arduino (and presumably in wrapper also)
* add mv - asm program doing same as cp then rm
* with a flag/argument, kernel in PC mode could mount given directory as a block device of sorts in /media.	this way we do not need to keep rebuilding home directory for example. call the kernelfsblockdevice format for these hostdirectory, and compile out if ARDUINO defined
* a disassembler is presumably doable in asm for running in userspace?
	* only has to parse instructions but we could either make a lib or just do it add hoc, then print a basic summary.
	* perhaps initially it just gets instruction len and prints it with addr etc like other one
* we can have priorities now where instructionspertick is changed per process
* add /dev/random (based on genuine entropy) and then base /dev/urandom on it (and improve PRNG used).
	* for the arduino we have some code somewhere which uses the timer jitter to produce 8bytes/s,
	* in the wrapper we can just read /dev/random in the host (using similar blocking logic as /dev/ttyS0 does with stdin/out).
	* the kernel will need a pool of say 8-32 bytes which it fills at the rate above, 8 bytes/s, until full.
	* Processes can read from this, popping from the front, or blocking if empty (until kernel generates another byte shortly after)
* the PC version of the kernel could be more like an emulator (with a gui showing for example pin states, including the special LED at pin 13, providing a reset button, etc)
* assembler: when generating call instruction, we can just push the actual return addr via a set16 call, rather than having to take r7 and doing inc9
* assembler: could now allow constants in alu ops via scratch register, e.g. in fib.s we do: ``mov r2 '0'; add r3 r3 r2``, instead we could do: ``add r3 r3 '0'``, which would get translated to: ``mov S 48; add r3 r3 S``.
* assembler: support trailing backslash to join lines (will be used in rpg tiles.s)
* assembler: warn in assembler if any symbols unused - this will probably need a flag or a set of flags for which warnings are generated

# Unsorted
* assembler: new 'noipreg' instruction/directive:
	* look for noipreg and set flag
	* if flag set, look for e.g. alu or load op using r7 as dest
	* then add a thing to mark lines as needed or not, and at first just debug this in the verbose output, but still generate the lines, and see if the output is sensible
	* once this works we can strip out unreachable lines before we gen machine code, then try including whole libraries for example, perhaps even whole of stdlib as one thing, hoping most is stripped out
* assembler can replace ``add rX rX y`` with ``incY rX``, if Y is 6 bits or less
	* do this after putting symbol labels in?
	* actually needs to recalc as it does etc, but can look for constants initially
* assembler: we can easily allow ``mov rX [symbol]`` without a scratch register, by doing ``mov rX symbol; load8/16 rX rX``
	* how to know which load to do?
	* perhaps we actually make it separate, so mov8 and mov16
	* do not allow the other direction just yet as it is tricky
	* would have to do:
		```
		mov rS symbol
		store8/16 rS rX
		```
* bytecode: idea of pushall/popall?
	* would fit easily in 1 byte spare instructions
	* might want to exclude r7 when popping, but if we did not we might still be able to use it for call and ret, we would ret to instruction after pushall, but this could be a jump to a location defined by a variable in memory, we could adjust this before doing a ret by a fixed amount to skip something, e.g.
		```
		ab delta 1
		call label:
			mov [delta] 0 ; set delta=0
			pushall ; save regs
			mov r0 [delta] ; ret jumps back here
			add r7 r7 r0
			mov r7 label ; skip this if delta=1 and go onto next instruction
		ret:
			mov [delta] 1 ; set delta=1 so we skip jump on return
			popall ; pop regs, including r7 to return us
		```
	* only other problem is this also clears output regs
	* if we did exclude r7, we could do pushall before call, and popall before ret, and then do standard stuff with r7
	* actually also it shouldn't mess with r6 the sp, this makes it more useful, because being 1 byte it works with our desire to reduce overhead of call+ret (which is something like 7 instructions currently, but many more in reality to protect registers in caller)
* bytecode: what if the skip command used opBReg to encode number of instructions to skip?
	* in fib.s we need to skip about 4 if we want to use skip to 'break out' instead of 'not break out'
	* so 3 bits is enough for this and other common cases
	* we also never need skipdist=0, so can also offset so that opBReg= 000=>1, 001=>2, ..., 111=>8 to give one more value
	* can change emulator to keep skipCounter rather than skipFlag
	* just need to be a little bit careful given that we may insert extra instructions such as nops where one might not expect
		* mov rX rY is implemented with OR followed by a NOP, we have plans to fix this however
		* later jmp rX might also use OR copy technique and try to insert a NOP so we will need to fix this also
	* a good solution is to allow a label as a skip dist argument
		* in this case the assembler would verify the number of instructions (at compile time) between skip and the label, before generating the right value
		* so instead of ```skiplt r3 4``` and 4 potentially being wrong, we have ```skiplt r3 loopend``` and if loopend is close enough, the assembler is happy, otherwise errors at compile time
        * if we make sure we currently set opBReg to 0 then in the future old programs will not need to be reassembled (opb=0 => skip 1 instruction, as skip currently does)
* disassembler: if we find 'rX=rY|rY' then just show rX=rY (same for rY&rY), with original in brackets afterwards
* disassembler: if we find 'set r7 constant' then insert a programatically generated label at the address specified by constant, and show instead 'jmp LABEL'. Can also do other things:
	* add newline and avoid printing addr etc
	* name labels based on addr
	* show original instruction in brackets after
	* so for example:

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
* emulator could implement many more syscalls if we desired

## Linking
### Static
When compiling statically all information is available to the assembler/compiler. So we take the main source file and append any included/linked source files, before doing another pass to fill in label addresses.

Alternatively an idea is to produce an object file per file/module - the same as a one produced as described below to be dynamic (so position-independant etc) - but then linking statically later being handled differently.

### Dynamic
Dynamic linking first requires producing a shared/dynamic library. This would be compiled slightly differently to a standard executable as follows:

* No need to setup stack initially - the program linking against the library and calling it will already have set this up.
* Forbid use of the equivalent to RAM allocations in assembly ('ab'/'aw'), so no variables can be put into RAM, except via the stack pointer.
* Must not have a 'main' function.
* A header should be prepended to the compiled output giving a list of all function offsets (their 0-based address, equivalently their offset in the .so file being generated). This header will probably not include strings of function names, but just be an implicit list (ordered perhaps by function name alphabetically)
* Any jumps or load/stores to symbols within the library need to be relative to the current instruction pointer (so e.g. jumping to IP+=x rather than fixed addr). Other pointers such as those passed to the lib do not need to be relative.

Compiling programs using shared libraries would also need some special logic:

* To load a dynamic library, programs would call a dlopen-like syscall. This returns the offset - pointing into our own progmem address space - that the library is 'loaded' at (this is only a virtual load, no copying is nor can be done), noting this as the offset for that library (storing this in RAM somewhere for use later).
* When calling a function in a dynamic library, we lookup the offset stored when we loaded the lib. That is used to read the header at the start of the lib's progmem data for the function we want to call. Adding the offset and the header value together gives us the address to jump to (or equivalently the address to load if a db/dw type symbol).

The kernel will also need updating to support this as follows:

* Loading a dynamic library will be done via a dlopen-like system call, with the process passing a path to the .so file to load. The kernel would lookup the .so size and find which region to allocate to in the process' progmem region, failing if no space. We will then need to open SOPATH etc, storing the fd and noting the region we have allocated. We return the offset to the calling process so they can actually accessed the psuedo-loaded data.
* All reads to the progmem region need checking to see whether they refer to the original program, a dynamic library, or out of range. If refers to a dynamic library need to subtract library offset from given address and read from there in the .so file (which will be open constantly much like the proc data and ram FDs).
* Kernel just needs an array per process of loaded libs, with offset and fd. Offset is 16 bit, fd 8, so looking at 3-4 btyes per entry. Should be fine to allow say 8 at max using 32 bytes of procdata. If a process is the first/last to use a given library (by looping over others to check), then open/close it as needed.
