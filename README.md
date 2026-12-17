# activemq for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for activemq 6.2.0-1,
packaged unmodified from the official upstream Docker image.
Official site: https://activemq.apache.org/components/classic/
Help / documentation: https://github.com/apache/activemq
Source repository: https://github.com/fe2131-art/tos-activemq
Publisher: fe2131-art

## Package contents

The submitted package (`activemq-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `activemq-fe2131art.lang`, `activemq-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-activemq#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the Apache-2.0 licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-activemq (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: this package makes no third-party API calls and sends no analytics or telemetry, and no network connector to another broker is configured. Only the web console port is published; the broker transport ports (OpenWire 61616, AMQP 5672, STOMP 61613, MQTT 1883, WebSocket 61614) and JMX 1099 are not published. The image's default credentials are replaced by a random admin password generated into admin-credentials.txt in the app data folder; anonymous broker access is disabled. Plain HTTP, trusted LAN only, never expose it to the internet.

## Licence

Upstream licence: Apache-2.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: this package makes no third-party API calls and sends no analytics or telemetry, and no network connector to another broker is configured. Only the web console port is published; the broker transport ports (OpenWire 61616, AMQP 5672, STOMP 61613, MQTT 1883, WebSocket 61614) and JMX 1099 are not published. The image's default credentials are replaced by a random admin password generated into admin-credentials.txt in the app data folder; anonymous broker access is disabled. Plain HTTP, trusted LAN only, never expose it to the internet.
