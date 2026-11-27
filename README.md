# Möykky Mail Server

The self-hosted email foundation of Möykky.

Möykky Mail is the email infrastructure of the Möykky ecosystem, designed to run on the customer's own Möykky computer.

This repository is a fork of Stalwart Mail Server, which serves as the foundation for Möykky's self-hosted email infrastructure.

## Project vision

Möykky is an Always-On Computer: a personal computer that also runs essential services continuously.

Email is one of those services.

Every Möykky can host its owner's email infrastructure, keeping mailboxes, identities and message storage under the customer's control.

Our goal is to provide a complete email experience without requiring customers to purchase a separate hosted email subscription.

One computer. One email environment. Your own infrastructure.

## Architecture

Möykky Mail consists of three main parts:

- Möykky Mail Server – the self-hosted email infrastructure, based on Stalwart.
- Möykky Mail Clients – desktop and mobile applications for accessing email.
- Väinö OS Integration – service lifecycle, configuration, monitoring, updates and backup management.

The server and clients are separate components, integrated into one consistent product experience.

## Technology foundation

Möykky Mail Server builds on Stalwart Mail Server.

Stalwart provides the underlying email protocols and services, allowing Möykky to focus on product integration, usability, security and system management rather than developing an email server from scratch.

Our evaluation and development priorities include:

- SMTP, IMAP and JMAP support
- Email storage and mailbox management
- Spam and phishing protection
- Authentication and transport security
- Multi-domain and multi-user support
- Backup and recovery
- Monitoring and service management
- Integration with Väinö OS

## Security and isolation

Email infrastructure is a security-sensitive component.

Möykky's intended architecture isolates the mail server from other applications and services running on the same physical computer.

The design prioritises:

- Dedicated service isolation
- Restricted network access
- Encrypted storage and backups
- Automated security updates
- Reliable backup and recovery
- Clear operational monitoring

## Development status

Early development / architecture evaluation.

The initial objective is to establish a reliable Stalwart-based mail server that can be managed as a native service within Väinö OS.

The broader Möykky Mail ecosystem will include:

| Component | Foundation | Status |
| --- | --- | --- |
| Mail Server | Stalwart | Forked / evaluation |
| Desktop Mail | Thunderbird | Planned fork |
| Mobile Mail | To be determined | Planned |
| Contacts | Nextcloud Contacts | Planned evaluation |
| Calendar | Nextcloud Calendar | Planned evaluation |
| Mail integration | Nextcloud Mail | Current client / planned fork |

The long-term objective is a unified Möykky experience across desktop and mobile devices.

## Relationship with upstream

This project is based on Stalwart Mail Server.

We aim to preserve compatibility with upstream security fixes, protocol support and important improvements.

Where possible, Möykky-specific functionality will be implemented as separate integration and management components rather than unnecessary modifications to the underlying mail server.

Upstream project:

https://github.com/stalwartlabs/stalwart

## Licensing

This repository is subject to the applicable upstream Stalwart licensing terms and the licenses of any modifications or additional components.

See the included license files and upstream licensing information before redistribution.

## About Möykky

Möykky is an Always-On Computer project built around the idea that people and organisations should be able to own and operate their own digital infrastructure.

Väinö OS is the operating system behind Möykky.

Möykky Mail is the email experience built on that infrastructure.

The customer owns the computer, controls the data and runs the services.

---

Part of the Möykky ecosystem.