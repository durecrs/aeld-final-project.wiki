# Schedule

Project board: https://github.com/users/durecs/projects/1

## Sprint 1 – Build system and virtual GPIO
| Issue | Assignee | Blocked by | Status |
|---|---|---|---|
| [#1 Create Buildroot external tree that boots on QEMU aarch64 with SSH and port forwarding](https://github.com/<TU_USUARIO>/aeld-final-project/issues/1) | @<TU_USUARIO> | – | In Progress |
| [#2 Enable gpio-sim and libgpiod, and create the virtual GPIO chip at boot](https://github.com/<TU_USUARIO>/aeld-final-project/issues/2) | @<TU_USUARIO> | #1 | Not Started |
| [#3 Build a gpioweb prototype as a Buildroot package (libgpiod set/get)](https://github.com/<TU_USUARIO>/aeld-final-project/issues/3) | @<TU_USUARIO> | #1, #2 | Not Started |

## Sprint 2 – Daemon and HTTP API (planned)
| Item | Assignee | Status |
|---|---|---|
| HTTP server in gpioweb (sockets + threads) with a JSON REST API | @durecs | Planned |
| Edge-event thread: log input changes to syslog; button N toggles LED N | @durecs | Planned |
| Daemon mode, signal handling, and the S99gpioweb init script | @durecs | Planned |

## Sprint 3 – Web UI, testing, and demo (planned)
| Item | Assignee | Status |
|---|---|---|
| HTML/JS web page: LED toggles, button state, "simulate press" | @durecs | Planned |
| Host-side automated test script (curl) plus documentation | @durecs | Planned |
| Final demo video and wiki update | @durecs | Planned |