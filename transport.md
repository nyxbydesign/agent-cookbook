# Transport basics

Read this page when work crosses a shell, SSH, HTTP, or data boundary. Start here and open only the reference that matches the current task.

- Identify each parser and execution layer. Minimize quoting boundaries; use explicit argument vectors, serializers, and UTF-8. Preserve raw bytes when format or integrity matters.
- Bind targets, accounts, and permissions before any write. Keep credentials out of arguments, logs, and diagnostics. Verify whether an authentication operation mutates credential state before calling it.
- Treat transport, command, application and published state as separate. Capture the exact exit or response status and confirm changes with an independent read of the intended target.
- Retry only genuine transient failures, with bounded backoff. First reconcile uncertain outcomes, including a timed-out wrapper whose remote or child process may still be running. Never retry a denial through a different route.
- Isolate failures with the smallest authorized read-only check. Preserve sanitized evidence and unrelated files, and stop if a proposed remedy changes scope or authority.

## On-demand references

- [PowerShell and Windows shell](transport/powershell.md): Use for PowerShell, Windows quoting, native processes, file paths and byte streams.
- [SSH and remote execution](transport/ssh.md): Use for SSH, guest execution, remote timeouts, command receipts and terminal-state recovery.
- [HTTP, API and authentication](transport/api.md): Use for HTTP clients, API schemas, authentication, browser request boundaries and network transports.
- [Parsing, encoding and artifact transfer](transport/data.md): Use for structured data, encoding, serialized records, source extraction, checksums and artifact transfer.
- [Git, GitHub and CI](transport/git.md): Use for worktree and index checks, GitHub APIs and CI evidence. Commit messages live in commit.md.
- [Android tooling and native verification](transport/android.md): Use for ADB, Gradle, emulators, instrumentation, Accessibility, rendering, and Android package custody.
- [Linux services and runtime operation](transport/services.md): Use for systemd, Linux service identity, package activation, isolation, recovery and health checks.
- [Toolchains, fixtures and diagnostic evidence](transport/verify.md): Use for language and build tooling, fixture validation, test outputs and bounded diagnostics.
