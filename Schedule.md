
Project board: https://github.com/users/durecrs/projects/1

## Sprint 1 – Build system and virtual GPIO
| Issue | Assignee | Blocked by | Status |
|---|---|---|---|
| [#1 Create Buildroot external tree that boots on QEMU aarch64 with SSH and port forwarding](https://github.com/durecrs/aeld-final-project/issues/1) | @durecrs | – | In Progress |
| [#2 Enable gpio-sim and libgpiod, and create the virtual GPIO chip at boot](https://github.com/durecrs/aeld-final-project/issues/2) | @durecrs | #1 | Not Started |
| [#3 Build a gpioweb prototype as a Buildroot package (libgpiod set/get)](https://github.com/durecrs/aeld-final-project/issues/3) | @durecrs | #1, #2 | Not Started |

## Sprint 2 – Daemon and HTTP API (planned)
| Item | Assignee | Status |
|---|---|---|
| HTTP server in gpioweb (sockets + threads) with a JSON REST API | @durecrs | Planned |
| Edge-event thread: log input changes to syslog; button N toggles LED N | @durecrs | Planned |
| Daemon mode, signal handling, and the S99gpioweb init script | @durecrs | Planned |

## Sprint 3 – Web UI, testing, and demo (planned)
| Item | Assignee | Status |
|---|---|---|
| HTML/JS web page: LED toggles, button state, "simulate press" | @durecrs | Planned |
| Host-side automated test script (curl) plus documentation | @durecrs | Planned |
| Final demo video and wiki update | @durecrs | Planned |