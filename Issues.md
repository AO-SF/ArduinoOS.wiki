[Home](https://github.com/AO-SF/ArduinoOS/wiki/Home)

**Issue**: Strange behavior/crashes when running on Arduino, but fine on PC version.

**Solution**: The kernel may be running out of RAM and so the stack is colliding with the heap. Try inspecting kernel log messages as these mention the amount of RAM free (the number immediately following ``fr`` gives the amount of bytes currently free). If this value is often around 100 or less there could be issues with certain call chains in the kernel using up this remaining memory for stack. To fix try killing some user space processes, or even reducing the amount of space allocated to ``/tmp`` by modifying ``KernelTmpDataPoolSize`` in ``kernel.c`` (or passing -DKERNELCUSTOMRAMSIZE=X in kernel makefile).

**Issue**: Code fails to upload

**Solution**: ???