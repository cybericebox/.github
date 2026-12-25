# Cyber ICE Box

A cyber range for training and CTF competitions: auto-checked tasks, isolated labs and a live scoreboard in one place.
The code is open, so you can run it on your own servers.

## What it gives you

- **A separate lab for every task.** Each task runs in its own isolated network with its own hosts, switches and
  routers. In a competition it is a network to attack; in a class it is a server to set up.
- **Two ways into a lab.** A one-click WireGuard profile, or a single host right in the browser: its web page or its console.
- **Automatic checking.** Simple tasks are verified with a flag. Training tasks are checked step by step, with no
  flags and no scoreboard.
- **Events you run yourself.** Format, registration, tasks from the catalog, pages and a live screen for the venue.
- **Fair play.** Flags are checked on the server, labs are isolated from each other, and the organizer sees every attempt.

## Repositories

Cyber ICE Box is two products. The laboratory works on its own. The platform runs on top of the laboratory.

### Laboratory

| Repository | What it is |
|---|---|
| [laboratory](https://github.com/cybericebox/laboratory) | Isolated training networks on Kubernetes: devices, VPN, browser access, filtered internet, checks. Any platform can drive it through one API |

### Platform

| Repository | What it is |
|---|---|
| [platform](https://github.com/cybericebox/platform) | The whole platform in one repository: the API server for users, events and tasks ([backend](https://github.com/cybericebox/platform/tree/develop/backend)) and four sites for [sign-in](https://github.com/cybericebox/platform/tree/develop/id), [administration](https://github.com/cybericebox/platform/tree/develop/admin), the [task catalog](https://github.com/cybericebox/platform/tree/develop/exercises) and [events](https://github.com/cybericebox/platform/tree/develop/event) |

### Tasks and documentation

| Repository | What it is |
|---|---|
| [test-exercises](https://github.com/cybericebox/test-exercises) | Example tasks, ready to import |
| [docs](https://github.com/cybericebox/docs) | The source of the documentation site |

## Documentation

[docs.cybericebox.com](https://docs.cybericebox.com/en/): the laboratory, the platform and how to install them. In Ukrainian and English.

## Contact

- Questions: contact@cybericebox.com
- Vulnerabilities: security@cybericebox.com ([security policy](https://github.com/cybericebox/.github/blob/main/SECURITY.md))

---

Supported by the V. V. Popovskyy Department of Infocommunication Engineering, Kharkiv National University of Radio
Electronics. Licensed under Apache-2.0.
