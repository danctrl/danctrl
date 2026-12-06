I'm Dan, based in Berlin. I run Apollo, my self-hosted homelab: three servers at three locations, all on Rocky Linux and RHEL. Services run as Podman Quadlets under systemd, Home Assistant runs in a VM, and the sites are linked through a NetBird VPN. A reverse proxy with CrowdSec handles incoming traffic. Deployment is pull-based GitOps: every host checks the repo every five minutes and applies a change only if the commit carries a valid SSH signature.

I also develop and adapt a few tools for my own use: Job Ops, OpenStudy and Regimen.
