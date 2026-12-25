# Cyber ICE Box

A cyber range for cybersecurity training and competitions.
The code is open, so you can run it on your own servers.

## What it gives you

- **A separate lab for every exercise.** An isolated L2/L3 network with vulnerable hosts: containers and virtual machines.
  In a competition it is a network to attack; in a class it is a server to set up.
- **Two ways into a lab.** A one-click WireGuard profile, or a single host right in the browser: a web page, a console
  or the desktop (VNC).
- **Competitions.** Jeopardy format, solo or in teams: participants find flags and compete on a live scoreboard.
- **Training.** An exercise can be split into steps, and every step is checked automatically.
- **Events you run yourself.** You prepare the exercises in the built-in editor and set up registration, pages and a live
  screen for the venue.
- **Fair play.** Flags are checked on the server, and the labs are isolated from one another. The organizer sees every
  attempt and can annul a solution.

## Repositories

- [platform](https://github.com/cybericebox/platform): the API server and the sites for sign-in, administration, the exercise catalog and events
- [laboratory](https://github.com/cybericebox/laboratory): isolated training networks on Kubernetes with VPN and browser access; works on its own too
- [test-exercises](https://github.com/cybericebox/test-exercises): example exercises, ready to import
- [docs](https://github.com/cybericebox/docs): the source of the documentation site

## Documentation

[docs.cybericebox.com](https://docs.cybericebox.com/en/): the laboratory, the platform and how to install them. In Ukrainian and English.

## Contact

- Questions: contact@cybericebox.com
- Vulnerabilities: security@cybericebox.com ([security policy](https://github.com/cybericebox/.github/blob/main/SECURITY.md))

---

Licensed under Apache-2.0.
