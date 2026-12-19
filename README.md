# nextrans for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for nextrans 0.1.0,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/derkezorm/nextrans
Help / documentation: https://github.com/derkezorm/nextrans
Source repository: https://github.com/fe2131-art/tos-nextrans
Publisher: fe2131-art

## Package contents

The submitted package (`nextrans-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `nextrans-fe2131art.lang`, `nextrans-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-nextrans#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the GNU Affero General Public License v3.0 licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-nextrans (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: no telemetry and no analytics. (1) GitHub update check: on by default (update_check=True) but it runs only when an operator device is registered for notices, or when the operator opens About (at most once a day) or presses Check now; it is a GET to api.github.com/repos/DerKezorm/nextrans/releases/latest that sends no account, file or usage data (only generic request headers), at most once per 24 hours. (2) Push relay https://push.nexapps.dev: only after an iPhone/iPad is registered as a device; it receives a device ticket and a payload already encrypted for that device, so the relay cannot read the content. (3) SMTP: off by default; if the operator configures a mail server, invitation, password-reset, sign-in and new-file notifications are sent through it (they contain the recipient address and the message text). (4) OpenID Connect: no provider is registered by default; if the operator adds one, sign-in contacts that provider (discovery, token, JWKS, userinfo and, when the account has no picture, the picture URL from the token). (5) Guest address check: only when the operator runs the server-limits check, a single GET goes to the guest address the operator entered. (6) Build time only: the image build fetches from sqlite.org and uses apt, npm and pip; the running container does not. No other outbound connections are made; data stays on this NAS except for these optional calls, and nothing is sent to the packager.

## Licence

Upstream licence: GNU Affero General Public License v3.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: no telemetry and no analytics. (1) GitHub update check: on by default (update_check=True) but it runs only when an operator device is registered for notices, or when the operator opens About (at most once a day) or presses Check now; it is a GET to api.github.com/repos/DerKezorm/nextrans/releases/latest that sends no account, file or usage data (only generic request headers), at most once per 24 hours. (2) Push relay https://push.nexapps.dev: only after an iPhone/iPad is registered as a device; it receives a device ticket and a payload already encrypted for that device, so the relay cannot read the content. (3) SMTP: off by default; if the operator configures a mail server, invitation, password-reset, sign-in and new-file notifications are sent through it (they contain the recipient address and the message text). (4) OpenID Connect: no provider is registered by default; if the operator adds one, sign-in contacts that provider (discovery, token, JWKS, userinfo and, when the account has no picture, the picture URL from the token). (5) Guest address check: only when the operator runs the server-limits check, a single GET goes to the guest address the operator entered. (6) Build time only: the image build fetches from sqlite.org and uses apt, npm and pip; the running container does not. No other outbound connections are made; data stays on this NAS except for these optional calls, and nothing is sent to the packager.
