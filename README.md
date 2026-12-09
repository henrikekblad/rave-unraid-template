# Rave for Unraid

The [Community Applications](https://forums.unraid.net/topic/38582-plug-in-community-applications/)
template for [Rave](https://github.com/henrikekblad/rave), a self-hosted webmail that collects
the mail of your Gmail, Outlook.com, work and other accounts into a mailbox of your own.

The template runs `ghcr.io/henrikekblad/rave-aio`: Rave and its mailbox store (Dovecot) in one
container, with one data folder. Attachment search is optional: run `apache/tika` beside it and
set *Tika URL*.

- Install and settings: [the Unraid guide](https://rave.sensnology.se/docs/unraid)
- All of Rave's documentation: [rave.sensnology.se/docs](https://rave.sensnology.se/docs/)
- Issues: [github.com/henrikekblad/rave/issues](https://github.com/henrikekblad/rave/issues)

This repository is copied from
[deploy/unraid](https://github.com/henrikekblad/rave/tree/main/deploy/unraid) in the Rave
repository; change the template there, not here.
