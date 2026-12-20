# Terms of Service (`terms-of-service.md`)

> Terms for using the MINIcodingAgent repository and software. MIT-licensed local coding agent; terms cover the agent's code-execution nature and provider egress.

## 1. Acceptance

By accessing, cloning, building, or running this repository, you agree to these terms.

## 2. What the software is

A local C++23 autonomous multi-model coding-agent harness (CLI REPL + optional Qt GUI). It indexes your repositories, plans tasks, runs tools, and may execute commands on your machine. It is a **personal/prototype tool**, not a hosted service or a support-backed product.

## 3. License & intellectual property

- **MIT License** (© 2026 sensation-emperor) — see [LICENSE](LICENSE). You may use/copy/modify/distribute per MIT with notice retention.
- Dependencies via vcpkg (fmt, spdlog, nlohmann-json, Boost, gtest, optional Qt) each under their own licenses.
- The `.agents/` process trail is part of the repo content (Apache-unrestricted under MIT); it documents the agent-driven development of this codebase.

## 4. Your data

- Prompts, code context, and tool data go to **whichever model provider you configure** — local (on-device) or cloud (off-machine; that provider's terms apply) ([privacy-policy.md](privacy-policy.md) §2).
- The authors receive nothing; no telemetry, no accounts.

## 5. Acceptable use

You may use the software to develop software. You must **not**:
- run it in **fully autonomous mode against repositories you don't own or can't lose** — the sandbox/execution modules are stubs; containment exists but OS-level sandboxing is not yet implemented ([security.md](security.md) S1);
- select cloud providers for code you must keep confidential without reading that provider's terms;
- misrepresent the stub modules as implemented, or the build as CI-proven (it isn't yet).

## 6. No warranty (DISCLAIMER)

THE SOFTWARE IS PROVIDED **"AS IS"**, WITHOUT WARRANTY OF ANY KIND — INCLUDING MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE, AND NON-INFRINGEMENT. Modules are partially stubbed; no CI runs the tests; build instructions carry `/workspace` residue ([spec-errors.md](spec-errors.md)). You accept all risk, including file changes or command execution by the agent.

## 7. Limitation of liability

To the maximum extent permitted by law, the authors shall **not** be liable for any claim or damages from use — including agent-executed commands, repository damage, model-provider egress, or dependency issues.

## 8. Not professional advice

Agent outputs are model-generated; not guaranteed-correct code or security advice.

## 9. Third-party components

Covered in §3; the project doesn't warrant them.

## 10. Changes

Terms may change; the version on `main` is current.

## 11. Contact

GitHub issues / Security Advisories on `sensation-emperor/MINIcodingAgent`.

## Related
- Privacy: [privacy-policy.md](privacy-policy.md) · Security: [security.md](security.md) · License: [LICENSE](LICENSE)