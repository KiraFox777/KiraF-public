# KiraF

**KiraF** — proprietary software project for automating real-estate listing workflows and integrating external platforms.

The project brings together listing collection and processing, data normalization, image handling, database-backed workflows, and integrations involving Avito, Cian, Youla, VK, and Telegram.

## Repository scope

This is a **curated public source repository**, not a mirror of the private development repository.

The private repository remains the primary development source. This repository contains only selected source files and high-level project documentation. Internal deployment configuration, environment files, credentials, operational identifiers, private datasets, local machine paths, internal work notes, and unrelated binary artifacts are intentionally excluded.

The published subset is not a complete, ready-to-deploy distribution. Some modules depend on components and data that are intentionally not published here.

## Selected source

- `address_utils.py` — address and street-name normalization.
- `listing_format.py` — normalization and formatting of listing characteristics.
- `district_house_rules.py` — reusable street/house district rules.

## Technology

The broader project uses Python, PostgreSQL, HTTP/API integrations, browser automation where required, and background processing.

Dependencies for the selected Python components and the broader application are listed in [requirements.txt](requirements.txt).

## Security

Never commit credentials, access tokens, private keys, production or staging environment files, database connection strings, personal data, or local browser profiles.

See [SECURITY.md](SECURITY.md).

## License

KiraF is **not open-source software**. All rights are reserved under the proprietary license in [LICENSE](LICENSE). Public visibility does not grant a general right to use, modify, redistribute, or commercialize the code. GitHub platform terms may separately permit platform functionality such as viewing or forking.

Third-party components remain subject to their own licenses and terms.
