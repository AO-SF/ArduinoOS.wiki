[Home](https://github.com/AO-SF/ArduinoOS/wiki/Home)

# Overview
Signals are a basic form of interprocess communication. Signals can be sent either by the kernel itself, or by user space processes via a system call, and contain only an id.

The main signal is the ``suicide`` signal, sent to processes when they should quit, because for example the system is shutting down, or the user has pressed ``Ctrl+C`` in the shell.

## List of Signals

| Id | Name | Description |
|---|------|-------------|
| 0 | interrupt | sent to shell on ctrl+c |
| 1 | user1 | unused by the system itself, can be used freely |
| 2 | user2 | see user1 |
| 3 | suicide | request for process to quit, tidy up any open files etc, and then die |
