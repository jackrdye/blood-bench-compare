# Security Policy

## Scope

`blood-bench-compare` executes user-supplied benchmark commands via `/bin/sh -c` (with explicit timeouts) and reads/writes local config, JSON, and baseline files. It declares zero `.Net` capability in `package.blood` (`[.Fs, .Process, .Env, .Stdio]`), and its statistical, parser, and reporting modules require zero capabilities (`needs {}`). Running benchmark configs from untrusted repositories executes arbitrary shell commands from those configs — use OS/container isolation for untrusted code.

## Reporting a Vulnerability

If you discover a security issue (such as parser panics/DoS on malformed inputs, unsafe path handling, or integer overflow in statistical computations), please report it privately via **GitHub Security Advisories** ("Security" → "Report a vulnerability") rather than opening a public issue.
