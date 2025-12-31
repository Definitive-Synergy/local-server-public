# CloudPOS Local Server - Releases

This repository contains official releases and changelogs for **CloudPOS Local Server**, a comprehensive Point of Sale (POS) system designed for hospitality, gaming, and retail businesses.

## About CloudPOS Server

CloudPOS Server is a Spring Boot-based backend server that provides a complete POS solution with rental/gaming facility management, kitchen display system (KDS), inventory tracking, member management, and comprehensive reporting capabilities.

### Key Features

- **Core POS System**: Product management, recipe system, modifiers, taxes, discounts, and specials
- **Rental & Gaming**: Facility management, rental sessions, player tracking, time-based pricing
- **Kitchen Display System (KDS)**: Real-time ticket management and kitchen messaging
- **Tab & Payments**: Tab management, payment splits, multiple payment methods, tip allocation
- **Member Management**: Member profiles, membership tiers, points system
- **Inventory & Stock**: Stock tracking, purchase tracking, unit conversions
- **Reporting**: Revenue reports, sales analytics, facility utilization, staff activity, and more
- **Real-time Updates**: WebSocket support for live updates across the system
- **Security**: JWT authentication with EC keys, role-based access control, comprehensive audit logging

### Technology Stack

- **Framework**: Spring Boot 3.5.7
- **Language**: Java 24
- **Database**: PostgreSQL with Flyway migrations
- **Authentication**: JWT with EC key pairs
- **Real-time**: WebSocket
- **Cloud Storage**: Cloudinary (images), Backblaze B2 (backups)
- **Integrations**: Firebase (push notifications), Mailgun (email), Twilio (SMS)
- **Deployment**: Docker, Docker Compose, Watchtower auto-updater

## Releases

All releases are published through this repository. Each release includes:
- Pre-built binaries/artifacts
- Installation scripts for Linux and Windows
- Complete changelog documenting all changes
- Upgrade instructions (when applicable)

Visit the [Releases](../../releases) page to download the latest version.

## Changelog

For a detailed history of changes, see [CHANGELOG.md](CHANGELOG.md) in the main server repository.

## Installation

CloudPOS Server is distributed as a Docker container for easy deployment. Installation scripts are provided for both Linux and Windows platforms.

Refer to the documentation included with each release for detailed installation instructions.

## System Requirements

- **Operating System**: Linux or Windows (with Docker support)
- **Database**: PostgreSQL 13+
- **Runtime**: Docker and Docker Compose
- **Memory**: Minimum 2GB RAM recommended
- **Storage**: Varies based on usage (database, logs, backups)

## License

This software requires a valid license for operation. Contact your provider for licensing information.

## Support

For support, feature requests, or bug reports, please contact your CloudPOS provider or system administrator.

## Version History

- **v1.0.1** (2025-12-30) - Bug fixes for release workflow
- **v1.0.0** (2025-12-29) - Initial release with full feature set

See the [CHANGELOG.md](CHANGELOG.md) for complete version history and detailed changes.