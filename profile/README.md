<p align="center">
  <!-- Place banner-dark.png and banner-light.png in profile/ next to profile/README.md (phyrex-net/.github/profile/) so the ./ paths resolve. -->
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./banner-dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="./banner-light.png" />
    <img src="./banner-light.png" alt="Phyrex — Software &amp; Systems Development, Implementation, and Automation" width="100%" />
  </picture>
</p>

# Phyrex

**Software & Systems Development, Implementation, and Automation.**

Phyrex builds custom multi-agent AI systems, voice agents, and practical workflow automation, then sets up and looks after what they run on: networks, VPN, cloud, and workspace tools. We build to a clear scope, test what holds up outside a launch thread, and stay on after go-live until your team is comfortable running it.

[phyrex.net](https://phyrex.net/) · Founder & CTO: [Preston Pruitt (@UID-2)](https://github.com/UID-2)

---

## Open Source

Tools and methods we pulled out of real agent setups and published so other builders can reuse them.

### Agent skills

- **[`remote-cdp-browser-profile`](https://github.com/phyrex-net/remote-cdp-browser-profile)** — OpenClaw skill for driving a Chrome that is already running on another machine, with its own screen and logged-in sessions, over CDP. Covers the debugging port, loopback forwarding, the SSRF allowlist, and a panel proof that tells "the window is up" apart from "you have control."
- **[`honest-checks`](https://github.com/phyrex-net/honest-checks)** — OpenClaw skill for health checks, deploy gates, monitors, and drift detectors whose silence is supposed to mean "all clear." Built around one rule: a check that cannot run and does not say so looks exactly like nothing to report.
- **[`meshnet-tls-front-door`](https://github.com/phyrex-net/meshnet-tls-front-door)** — OpenClaw skill for putting HTTPS in front of a loopback-only service and reaching it over NordVPN Meshnet. Local CA, SANs for the mesh hostname and address, a TLS proxy to `127.0.0.1`, and a verification that proves the handshake rather than the port.

### Multi-agent tooling and methods

- **[`grokbot-postoffice`](https://github.com/phyrex-net/grokbot-postoffice)** — A validated, token-authenticated post office between Grok Bot and OpenClaw. JSON envelope protocol, a shared-token writer that refuses bad or missing tokens, and a poller that validates every envelope. No shared writable brain.
- **[`magi-council`](https://github.com/phyrex-net/magi-council)** — A council method: three frontier models from three families draft independently, then one plan is synthesized along the fault lines. Includes the failure modes, with dates, because agreement is the weakest evidence the method produces.

---

More demos and the multi-agent starter kit live at [github.com/UID-2](https://github.com/UID-2).

Start a project or send a spec at [phyrex.net](https://phyrex.net/).
