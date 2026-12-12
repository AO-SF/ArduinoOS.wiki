[Home](https://github.com/AO-SF/ArduinoOS/wiki/Home)

**Issues**: No output when running on Arduino , but fine on PC version.

**Solution**: Ensure the kernel has been uploaded and you are connecting to the correct serial port (e.g. ``/dev/ttyACM0``) and with the correct BAUD rate of 115200 (9600 before December 2026; set by ``SERIALBAUD`` in ``src/kernel/Makefile``). After connecting with e.g. ``screen`` sometimes pressing the reset button on the board will help. It is also worth noting that it can take much longer to boot on the Arduino compared to a standard PC - up to around 10-30s, so be patient if it appears that nothing is happening. If the shell prompt still does not appear after this time, consider changing the kernel logging level to also include `info` type entries by modifying top of ``kernelBoot`` function in ``kernel.c``, and re-running. You should now be able to locate the sticking point.

---

**Issue**: Strange behavior/crashes when running on Arduino, but fine on PC version.

**Solution**: The kernel may be running out of RAM and so the stack is colliding with the heap. Try inspecting kernel log messages as these mention the amount of RAM free (the number immediately following ``fr`` gives the amount of bytes currently free). If this value is often around 100 or less there could be issues with certain call chains in the kernel using up this remaining memory for stack. To fix try mounting less virtual devices, or even reducing the amount of space allocated to ``/tmp`` by modifying ``KernelRamSize`` in ``kernel.c`` (or passing -DKERNELCUSTOMRAMSIZE=X in kernel makefile).

---

**Issue**: ``make upload`` fails - code fails to upload

**Solution**: Check the path is correct in the root Makefile - by default it expects the Arduino to be at ``/dev/ttyACM0``. If it still fails it could be permissions related, try running as root first to see if this fixes the issue. If it does, you may need to add yourself to the `dialout` group (there is much information online about this, see e.g. (https://www.arduino.cc/en/guide/linux)).