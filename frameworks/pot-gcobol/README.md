# pot-gcobol

An HTCPCP pot in COBOL, compiled with gcobol 16 (GCC's COBOL front end).
Source: https://github.com/cobolverse/http-arena-gcobol (`pot.cbl`, branch `claude/menu-406`).
The Dockerfile pulls the image built from that source, pinned by digest.

Settings other than the defaults:

- One process per CPU of the affinity mask, each with its own `0.0.0.0:8080` listener (`SO_REUSEADDR`, `SO_REUSEPORT`, `TCP_NODELAY`).
- Each process waits with io_uring where the kernel allows it, and with epoll where it doesn't.
- Built with `gcobol-16 -O2 -fno-strict-aliasing`.
- Every response is built for its request from its own bytes, the 406 menu included; nothing is cached.
