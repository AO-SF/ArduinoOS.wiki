[Home](https://github.com/AO-SF/ArduinoOS/wiki/Home)

This is a guide on writing new programs to run in user space.

# Requirements
* Ensure you have obtained the source repository as explained [here](https://github.com/AO-SF/ArduinoOS/wiki/Downloading), and have compiled all tools as described in the [PC Quick Start Guide](https://github.com/AO-SF/ArduinoOS/wiki/PC20Quick%20Start%20Guide).

# Bytecode and Assembly Languages
In final 'machine code' form, all user space programs use a custom format know as the 'bytecode language'. This is a RISC style instruction set, prefering to use data in registers with separate load/store instructions to access RAM. See [Bytecode Language](https://github.com/AO-SF/ArduinoOS/wiki/Bytecode-Language) for more information.

However while very compact, the Bytecode representation is very difficult to program in, and so an assembly language and assembler have been developed. In addition, a disassembler has also been written to help inspect and verify the assembler's output. These can be invoked by running ``./bin/assembler`` and ``./bin/disassembler``.

# Hello World!
The following example shows how one would use the assembly language, along with the its standard library, to write a basic program which outputs 'Hello world!'.

```
; helloworld.s - basic assembly example

; include standard library files we need for puts0 and exit calls
requireend lib/std/io/fput.s
requireend lib/std/proc/exit.s

; define our message (as a constant)
db msg 'Hello world!\n',0

; print msg to stdout
mov r0 msg
call puts0

; exit
mov r0 0
call exit

```

This can be assembled by running ``./bin/assembler helloworld.s helloworld``, producing the ``helloworld`` output executable. As this is a fairly simple program, to test it we do not need to worry about 'installing' it to the operating system itself, but can simply use the much more basic emulator by running ``./bin/emulator helloworld``.

As an example, the following shows the output from the disasembler ran on the helloworld executable:
```
       Addr Instruction Description
000000=0000      2F=/   r5=*r7
000001=0001      2F=/   r5=*r7
000002=0002  DE8000=... r6=32768
000005=0005  D8007F=... r0=127
000008=0008  DD0013=... r5=19
000011=000B    FB75=.u  call r5 r6 (call)
000013=000D      80=.   r0=0
000014=000E  DD006B=..k r5=107
000017=0011    FB75=.u  call r5 r6 (call)
000019=0013    EE40=.@  r1=r0|r0
000021=0015      80=.   r0=0
000022=0016  DF0019=... r7=25
000025=0019    EE89=..  r2=r1|r1
000027=001B    EE40=.@  r1=r0|r0
000029=001D  D80206=... r0=518
000032=0020      C1=.   syscall
000033=0021  DF0024=..$ r7=36
000036=0024      70=p   *r6=r0
000037=0025    E180=..  r6++
000039=0027    FB8B=..  [r6]=r1, r6+=2 (16 bit push)
000041=0029    FB93=..  [r6]=r2, r6+=2 (16 bit push)
000043=002B    EE12=..  r0=r2|r2
000045=002D  DD0070=..p r5=112
000048=0030    FB75=.u  call r5 r6 (call)
000050=0032    EF00=..  r4=r0|r0
000052=0034  D80101=... r0=257
000055=0037    FAF4=..  r6-=2, r3=[r6] (16 bit pop)
000057=0039    FAB4=..  r6-=2, r2=[r6] (16 bit pop)
000059=003B    E380=..  r6--
000061=003D      0E=.   r1=*r6
000062=003E      C1=.   syscall
000063=003F    FBF4=..  r6-=2, r7=[r6] (16 bit pop)
000065=0041    EE40=.@  r1=r0|r0
000067=0043      80=.   r0=0
000068=0044  DF0047=..G r7=71
000071=0047    EE89=..  r2=r1|r1
000073=0049    EE40=.@  r1=r0|r0
000075=004B  D80206=... r0=518
000078=004E      C1=.   syscall
000079=004F  DF0058=..X r7=88
000082=0052    EE89=..  r2=r1|r1
000084=0054      90=.   r1=0
000085=0055  DF0058=..X r7=88
000088=0058    EEF6=..  r3=r6|r6
000090=005A      72=r   *r6=r2
000091=005B    E180=..  r6++
000093=005D    EE89=..  r2=r1|r1
000095=005F    EE40=.@  r1=r0|r0
000097=0061  D80101=... r0=257
000100=0064    D401=..  r4=1
000102=0066      C1=.   syscall
000103=0067    E380=..  r6--
000105=0069    FBF4=..  r6-=2, r7=[r6] (16 bit pop)
000107=006B    EE40=.@  r1=r0|r0
000109=006D    D000=..  r0=0
000111=006F      C1=.   syscall
000112=0070    FB83=..  [r6]=r0, r6+=2 (16 bit push)
000114=0072    EE40=.@  r1=r0|r0
000116=0074  D80601=... r0=1537
000119=0077      A0=.   r2=0
000120=0078      C1=.   syscall
000121=0079    FA74=.t  r6-=2, r1=[r6] (16 bit pop)
000123=007B    E601=..  r0=r0-r1
000125=007D    FBF4=..  r6-=2, r7=[r6] (16 bit pop)
000127=007F      48=H   *r1=r0
000128=0080      65=e   *r4=r5
000129=0081      6C=l   *r5=r4
000130=0082      6C=l   *r5=r4
000131=0083      6F=o   *r5=r7
000132=0084      20=.   r4=*r0
000133=0085      77=w   *r6=r7
000134=0086      6F=o   *r5=r7
000135=0087      72=r   *r6=r2
000136=0088      6C=l   *r5=r4
000137=0089      64=d   *r4=r4
000138=008A      21=!   r4=*r1
000139=008B      0A=.   r1=*r2
000140=008C      00=.   r0=*r0
```