<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/home-mandate/.github/main/profile/assets/hm-lockup-dark.svg">
  <img src="https://raw.githubusercontent.com/home-mandate/.github/main/profile/assets/hm-lockup.svg" alt="Home-Mandate – AI is coming home. Decide what it may do." width="400">
</picture>

Home-Mandate lets every household decide what an AI agent may do – allow, ask or
deny – before anything happens. Every agent gets its own mandate: single actions,
limits, times of day, a confirmation on your phone and a tamper-evident log.

**How it fits together**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/home-mandate/.github/main/profile/assets/architecture-dark.svg">
  <img src="https://raw.githubusercontent.com/home-mandate/.github/main/profile/assets/architecture.svg" alt="AI agents reach the gateway at home over MCP, from the cloud through a relay or directly from the home network. The gateway decides; adapters connect it to Home Assistant, KNX (planned) and other platforms and their devices. Underneath: the Relay Specification, the Home-Mandate Specification and the planned Gateway Specification." width="960">
</picture>

The **gateway** is the only place that decides. Agents talk to the gateway alone,
over MCP with OAuth, and never get a token for the platform behind it. The gateway
holds the household's mandates, asks the household where a mandate says so, writes
the tamper-evident audit log and offers a web UI and a complete API. There is one
gateway, written in Go, for every platform.

An **adapter** connects the gateway to one platform. It reports devices and rooms,
carries out what the gateway has allowed, delivers notifications and, where the
platform has users, signs people in. It never decides. Adapters written in Go run
inside the gateway; adapters in any other language connect to the gateway's API.
Home Assistant is the first adapter, KNX is planned, and anyone can write one for
another platform.

A **relay** lets agents in the cloud reach the gateway at home without opening a
port. Anyone may run one. TLS ends at home, so the relay only forwards encrypted
bytes, and the gateway watches Certificate Transparency logs for certificates issued
in its name. Agents in the home network, or behind a proxy of your own, connect
directly.

Open **specifications** keep all of this checkable. The Home-Mandate Specification
defines mandates, how a request is decided and the audit log; the reference in Go
and an independent implementation in TypeScript pass the same conformance cases;
independent implementations in Python and Java are in development. The
Relay Specification defines how relays and gateways work together, with tests for
operators. A Gateway Specification for the public API and the adapter protocol will
follow once the gateway runs on its own.

**Where we are:** today the gateway is part of ha-home-mandate. It moves into its own
repository, [gateway](https://github.com/home-mandate/gateway), before ha-home-mandate 1.0.
There is no code there yet, but its issues already say what it has to do, and comments are
welcome. KNX and the Gateway Specification come after that.

| Repository | What it is | License |
|---|---|---|
| [spec](https://github.com/home-mandate/spec) | The Home-Mandate Specification: data model, evaluation rule, vocabulary, JSON schemas, conformance cases and test tool; reference evaluator in Go | CC BY 4.0 (text), Apache 2.0 |
| [spec-ts](https://github.com/home-mandate/spec-ts) | Independent TypeScript implementation of the specification | Apache 2.0 |
| [spec-py](https://github.com/home-mandate/spec-py) | Independent Python implementation of the specification (in development), maintained by [MuriloDPV](https://github.com/MuriloDPV) | Apache 2.0 |
| [spec-java](https://github.com/home-mandate/spec-java) | Independent Java implementation of the specification (in development), maintained by [smitopher](https://github.com/smitopher) | Apache 2.0 |
| [ha-home-mandate](https://github.com/home-mandate/ha-home-mandate) | Home-Mandate for Home Assistant: the gateway that enforces mandates in front of Home Assistant | AGPL-3.0-or-later |
| [gateway](https://github.com/home-mandate/gateway) | The gateway for every platform, with adapters for Home Assistant and others (no code yet, requirements in the issues) | Apache 2.0 |
| [relay-spec](https://github.com/home-mandate/relay-spec) | The Home-Mandate Relay Specification: how a gateway at home is reached by cloud agents through a relay that anyone may run, without opening ports; TLS ends at home, the relay only forwards encrypted bytes. Conformance tests for operators, reference code in Go (draft) | CC BY 4.0 (text), Apache 2.0 |
| [home-mandate.org](https://github.com/home-mandate/home-mandate.org) | Source of the website [home-mandate.org](https://home-mandate.org) | Apache 2.0, CC BY 4.0 (texts) |

**Start here:** [home-mandate.org](https://home-mandate.org) explains mandates in plain
words · the [playground](https://home-mandate.org/playground/) runs in your browser ·
implementers start with the [specification](https://home-mandate.org/spec/v0/).

The specification is open and vendor-neutral: any product can implement it and prove
its conformance with the public test suite.

**Security:** please report vulnerabilities privately through GitHub's
"Report a vulnerability" in the affected repository.

**Working together:** [governance](https://github.com/home-mandate/.github/blob/main/GOVERNANCE.md) ·
[contributing](https://github.com/home-mandate/.github/blob/main/CONTRIBUTING.md) ·
[releasing](https://github.com/home-mandate/.github/blob/main/RELEASING.md) ·
[code of conduct](https://github.com/home-mandate/.github/blob/main/CODE_OF_CONDUCT.md) ·
[implementations](https://github.com/home-mandate/.github/blob/main/IMPLEMENTATIONS.md) ·
[name and logo](https://github.com/home-mandate/.github/blob/main/TRADEMARKS.md).

"Home-Mandate" is a trademark filed with the German Patent and Trade Mark Office
(DPMA, application 302026256047.4). The logo is © 2026 Markus Mazurczak.
