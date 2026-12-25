# Cyber ICE Box

A cyber range for training and CTF competitions.
The code is open, so you can run it on your own servers.

## What it gives you

- **A separate lab for every task.** Each task runs in its own isolated network with its own hosts, switches and
  routers. In a competition it is a network to attack; in a class it is a server to set up.
- **Two ways into a lab.** A one-click WireGuard profile, or a single host right in the browser: its web page or its console.
- **Automatic checking.** Simple tasks are verified with a flag. Training tasks are checked step by step, with no
  flags and no scoreboard.
- **Events you run yourself.** Format, registration, tasks from the catalog, pages, a live scoreboard and a live screen for the venue.
- **Fair play.** Flags are checked on the server, and the organizer sees every attempt.

## Repositories

- [platform](https://github.com/cybericebox/platform): the API server and the sites for sign-in, administration, the task catalog and events
- [laboratory](https://github.com/cybericebox/laboratory): isolated training networks on Kubernetes with VPN and browser access; works on its own too
- [test-exercises](https://github.com/cybericebox/test-exercises): example tasks, ready to import
- [docs](https://github.com/cybericebox/docs): the source of the documentation site

## Documentation

[docs.cybericebox.com](https://docs.cybericebox.com/en/): the laboratory, the platform and how to install them. In Ukrainian and English.

## Contact

- Questions: contact@cybericebox.com
- Vulnerabilities: security@cybericebox.com ([security policy](https://github.com/cybericebox/.github/blob/main/SECURITY.md))

---

Supported by the V. V. Popovskyy Department of Infocommunication Engineering, Kharkiv National University of Radio
Electronics. Licensed under Apache-2.0.
