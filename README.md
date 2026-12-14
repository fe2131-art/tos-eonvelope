# eonvelope for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for eonvelope 0.8.1,
packaged unmodified from the official upstream Docker image.
Official site: https://gitlab.com/Dacid99/eonvelope
Help / documentation: https://eonvelope.readthedocs.io/
Source repository: https://github.com/fe2131-art/tos-eonvelope
Publisher: fe2131-art

## Package contents

The submitted package (`eonvelope-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `eonvelope-fe2131art.lang`, `eonvelope-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-eonvelope#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the AGPL-3.0 licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-eonvelope (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: this package makes no outbound calls by default and sends no telemetry; there is no update check. The server only contacts mail servers an admin adds (IMAP, POP, Exchange, JMAP, to fetch mail into the archive) and only sends mail through an SMTP server an admin configures. The bundled RabbitMQ broker and Celery workers talk only to each other on loopback. Sign in as admin with the password generated on first start into archive/.secrets/admin-password.txt in the app data folder (mode 600, never printed to the log); there is no default password, and self-registration is off. The server is HTTPS-only with the self-signed certificate baked into the upstream image, so browsers warn about the certificate; keep port 18711 on a trusted LAN only and never expose it directly to the internet. This package is not affiliated with or endorsed by the Eonvelope project.

## Licence

Upstream licence: AGPL-3.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: this package makes no outbound calls by default and sends no telemetry; there is no update check. The server only contacts mail servers an admin adds (IMAP, POP, Exchange, JMAP, to fetch mail into the archive) and only sends mail through an SMTP server an admin configures. The bundled RabbitMQ broker and Celery workers talk only to each other on loopback. Sign in as admin with the password generated on first start into archive/.secrets/admin-password.txt in the app data folder (mode 600, never printed to the log); there is no default password, and self-registration is off. The server is HTTPS-only with the self-signed certificate baked into the upstream image, so browsers warn about the certificate; keep port 18711 on a trusted LAN only and never expose it directly to the internet. This package is not affiliated with or endorsed by the Eonvelope project.
