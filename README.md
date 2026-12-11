<div align="center">
  <a href="https://nops.app">
    <img alt="N-Ops" src="https://docs.nops.app/img/logo.svg" width="300px">
  </a>
  <br>
  <strong>The agent, org proxy and orchestrator for N-Ops, the open-source infrastructure control plane.</strong>
  <br>
  <strong>Written in Go, talking over gRPC.</strong>
</div>
<br>
<p align="center">
  <a href="https://github.com/Neko-Nik-Org/N-Ops-Agent/blob/main/LICENSE">
    <img src="https://img.shields.io/github/license/Neko-Nik-Org/N-Ops-Agent" alt="License">
  </a>
  <img src="https://img.shields.io/github/languages/code-size/Neko-Nik-Org/N-Ops-Agent" alt="GitHub code size">
  <img src="https://img.shields.io/github/commit-activity/w/Neko-Nik-Org/N-Ops-Agent" alt="GitHub commit activity">
  <img src="https://img.shields.io/github/last-commit/Neko-Nik-Org/N-Ops-Agent" alt="GitHub last commit">
  <a href="https://github.com/Neko-Nik-Org/N-Ops-Agent/issues">
    <img src="https://img.shields.io/github/issues/Neko-Nik-Org/N-Ops-Agent" alt="GitHub issues">
  </a>
  <a href="https://github.com/Neko-Nik-Org/N-Ops-Agent/pulls">
    <img src="https://img.shields.io/github/issues-pr/Neko-Nik-Org/N-Ops-Agent" alt="GitHub pull requests">
  </a>
  <a href="https://github.com/Neko-Nik-Org/N-Ops-Agent/releases">
    <img src="https://img.shields.io/github/v/release/Neko-Nik-Org/N-Ops-Agent.svg?style=flat" alt="GitHub Release">
  </a>
</p>

_N-Ops Agent_ is the server-side part of [N-Ops](https://nops.app), built by Neko Nik in partnership with YSPL. It has three programs: the **agent**, a daemon on each managed Linux server that runs typed plugin operations and sends heartbeats; the **org proxy**, one per organization, which agents connect out to over mTLS; and the **orchestrator**, which validates server joins and records server status.

N-Ops is in early development; [Project status](https://docs.nops.app/get-started/status) lists what works today.

## Full Documentation

- **Website:** [nops.app](https://nops.app)
- **Docs:** [docs.nops.app/agent](https://docs.nops.app/agent)
- **Build it from source:** [Agent](https://docs.nops.app/contributing/agent)
- **Docs repo:** [github.com/Neko-Nik-Org/N-Ops-Docs](https://github.com/Neko-Nik-Org/N-Ops-Docs)

---

## **Security**

Report vulnerabilities privately, as described in [Reporting a vulnerability](https://docs.nops.app/security/reporting-vulnerabilities), not in public issues. **Never post real production secrets, session tokens, private keys, or credentials** in issues, pull requests, or public discussions.

---

## **Contributing**

Bug reports, feature proposals and documentation improvements are welcome. See [Contributing](https://docs.nops.app/contributing) for how to help.

---

## **License**

- **Code (Software)**: Licensed under [GPL-3.0](LICENSE)
