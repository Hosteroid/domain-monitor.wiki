# Domain Monitor Wiki

Welcome to the official documentation for **[Domain Monitor](https://github.com/Hosteroid/domain-monitor)**, a free, open-source, self-hosted application for tracking domain names, expiration dates, DNS records, and SSL certificates.

Domain Monitor uses **RDAP and WHOIS** to retrieve domain registration information and runs scheduled checks to notify you when something needs attention. You host the application and control your own domains, monitoring schedules, and notification channels.

> **New here?** Start with the [installation guide](https://github.com/Hosteroid/domain-monitor#-quick-start), then return to this wiki for configuration guides and troubleshooting.

## Documentation

| Guide | Description |
| --- | --- |
| **[Lookup Servers](Lookup-Servers)** | Find and configure RDAP/WHOIS servers for TLDs that IANA does not fully cover; import known servers and troubleshoot lookup errors. |
| [Installation and requirements](https://github.com/Hosteroid/domain-monitor#-quick-start) | Install Domain Monitor, configure the database, and complete the web installer. |
| [Configuration and notifications](https://github.com/Hosteroid/domain-monitor#-configuration) | Configure the application, email delivery, and notification channels. |
| [Usage guide](https://github.com/Hosteroid/domain-monitor#-usage-guide) | Add domains, create notification groups, and configure monitoring. |
| [Changelog](https://github.com/Hosteroid/domain-monitor/blob/main/CHANGELOG.md) | Review new features, fixes, and upgrade notes. |
| [Releases](https://github.com/Hosteroid/domain-monitor/releases) | Download published versions. |

## What can Domain Monitor do?

- **Domain expiration monitoring** — Check registration status and expiration dates, with configurable reminders before and after expiry.
- **RDAP and WHOIS lookups** — Query registry servers through a TLD Registry populated from IANA data and your own overrides.
- **DNS monitoring** — Track DNS records, detect changes, and discover subdomains through DNS scans.
- **SSL certificate monitoring** — Check certificate validity and expiry, with separate reminder schedules.
- **Domain watchlists** — Follow names you want to acquire and receive lifecycle updates as their status changes.
- **Multi-channel notifications** — Send alerts by email, Telegram, Discord, Slack, Mattermost, Pushover, or custom webhooks.
- **Notification groups** — Organize domains and choose which alert types and delivery channels each group receives.
- **Dashboard and history** — See domain status, upcoming expirations, SSL health, and notification history.

## Getting started

1. **Install Domain Monitor.** Follow the [Quick Start instructions](https://github.com/Hosteroid/domain-monitor#-quick-start). Requirements include PHP 8.1+, MySQL 5.7+ or MariaDB 10.3+, Composer, a web server, and cron support.
2. **Complete the web installer.** Configure the database connection and create your administrator account.
3. **Import TLD data.** In **TLD Registry**, select **Import TLDs** to load the known RDAP and WHOIS endpoints from IANA.
4. **Add a domain.** Go to **Domains** → **Add Domain**, enter the name, and optionally assign it to a notification group.
5. **Configure notifications.** Set up your preferred channels and reminder schedule in **Settings** and **Notification Groups**.
6. **Enable scheduled monitoring.** Copy the cron commands shown under **Settings** → **System**, so checks run automatically.

For an alternative deployment method, see the [Docker setup files](https://github.com/Hosteroid/domain-monitor/tree/main/domain-monitor-docker).

## How domain lookups work

Domain Monitor looks up registration data using **RDAP first**, then **WHOIS** when needed. The server addresses come from the **TLD Registry**, which can be populated using IANA's published information.

Not every registry publishes a usable server or an expiration date. If a lookup fails, you can configure an additional endpoint or enter a **Manual Expiration Date** for the domain. Expiry reminders can still use that saved date, and DNS and SSL monitoring can continue independently.

**See [Lookup Servers](Lookup-Servers)** for known endpoints, CSV imports, error explanations, and instructions for adding servers manually.

## Troubleshooting

| Problem | Where to start |
| --- | --- |
| A domain shows **Error** or **Registration data could not be read** | Check [Lookup Servers](Lookup-Servers) and the domain's WHOIS details. |
| No expiration date is available | Check whether the registry publishes one; if not, use **Edit** → **Manual Expiration Date**. |
| Domain checks are not running | Check the scheduled commands under **Settings** → **System** and review cron logs. |
| Alerts are not arriving | Check the notification group's enabled alert types, channel configuration, and notification logs. |
| DNS or SSL data is missing | Confirm monitoring is enabled for that domain and run a manual refresh. |

## Community and support

Domain Monitor is developed and maintained by **[Hosteroid](https://hosteroid.uk)**.

- [Report a bug or request a feature](https://github.com/Hosteroid/domain-monitor/issues)
- [Ask questions and join discussions](https://github.com/Hosteroid/domain-monitor/discussions)
- [Contributing guidelines](https://github.com/Hosteroid/domain-monitor/blob/main/CONTRIBUTING.md)
- [Source code](https://github.com/Hosteroid/domain-monitor)

Domain Monitor is released under the **[MIT License](https://github.com/Hosteroid/domain-monitor/blob/main/LICENSE)**.
