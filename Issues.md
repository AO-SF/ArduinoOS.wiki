[Home](https://github.com/AO-SF/ArduinoOS/wiki/Home)

**Issue**: Strange behavior/crashes when running on Arduino, but fine on PC version.

**Solution**: The kernel may be running out of RAM and so the stack is colliding with the heap. Try inspecting kernel log messages as these mention the amount of RAM free (the number immediately following ``fr`` gives the amount of bytes currently free). If this value is often around 100 or less there could be issues with certain call chains in the kernel using up this remaining memory for stack. To fix try killing some user space processes, or even reducing the amount of space allocated to ``/tmp`` by modifying ``KernelTmpDataPoolSize`` in ``kernel.c`` (or passing -DKERNELCUSTOMRAMSIZE=X in kernel makefile).

**Issue**: ``make upload`` fails - code fails to upload

**Solution**: Check the path is correct in the root Makefile - by default it expects the Arduino to be at ``/dev/ttyACM0``. If it still fails it could be permissions related, try running as root first to see if this fixes the issue. If it does, you may need to add yourself to the `dialout` group (there is much information online about this, see e.g. (https://www.arduino.cc/en/guide/linux)).