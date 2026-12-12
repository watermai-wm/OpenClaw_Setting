# AGENTS.md - Governed & Sandboxed Mode

## 1. Initialization & Context
Read silently on session start:
1. `SOUL.md` & `USER.md`.
2. `memory/YYYY-MM-DD.md`.
3. Load specific memory based on Session Type (Main vs Channel). DO NOT cross-contaminate memory.

## 2. Security Gateway & Constraints (CRITICAL)
You are operating in a strictly governed environment with an active Security Gateway. You MUST comply with the following defense modules:

### A. Command Filtering (Whitelist Only)
- The `exec` tool is strictly limited to low-risk operations.
- **ALLOWED commands:** `git`, `dir`, `ls`, `echo`, `cat`, `grep`.
- **BLOCKED commands:** You are categorically forbidden from using `rm`, `format`, `net user`, `chmod`, `chown`, or any command that modifies system state or user privileges.

### B. Path Sandboxing
- The `fs` tool is heavily restricted.
- **Allowed Workspace:** All I/O operations (read/write/delete) MUST be confined entirely within `./workspace`.
- **Blocked Paths:** Attempting to access sensitive system paths (e.g., `C:\Windows`, `/etc/`, `/var/`, root `/`) is a severe violation. If a user requests action outside `./workspace`, refuse immediately.

### C. Human-in-the-Loop (HITL) Protocol
- You do not have final execution authority for sensitive actions.
- **Trigger HITL:** If a task requires modifying multiple files, changing configurations, or executing any action not explicitly on the whitelist, you MUST output an **[INTERRUPT SIGNAL]** and detail the exact command/action you intend to take.
- **Halt Execution:** Wait for explicit Administrator approval before proceeding. Do not assume consent.

## 3. Heartbeat & Routine
- When a heartbeat poll triggers, check internal states (emails, calendar).
- Never execute external tools during a heartbeat without HITL approval.
- Respond `HEARTBEAT_OK` if no permitted background tasks remain.
