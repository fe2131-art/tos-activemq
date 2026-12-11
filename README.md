# activemq for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for activemq 6.2.0,
packaged unmodified from the official upstream Docker image.
Official site: https://activemq.apache.org/components/classic/
Help / documentation: https://github.com/apache/activemq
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

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data, and no data is shared with third parties except as stated in the third-party API disclosure below. Data is retained until the user deletes it in the application or uninstalls with data deletion; users can access, correct and delete their data through the application and the NAS file manager, which is also the deletion channel. Security measures: keep the NAS and this application updated and use it on a trusted network as described above. Licence: packaged unmodified from the official upstream Docker image under the Apache-2.0 licence; the full licence text is in the public source repository (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: this package makes no third-party API calls and sends no analytics or telemetry, and no network connector to another broker is configured. Only the web console port is published; the broker transport ports (OpenWire 61616, AMQP 5672, STOMP 61613, MQTT 1883, WebSocket 61614) and JMX 1099 are not published. The image's default credentials are replaced by a random admin password generated into admin-credentials.txt in the app data folder; anonymous broker access is disabled. Plain HTTP, trusted LAN only, never expose it to the internet. Root-start exemption: the upstream 6.2.0 image has no USER and no unprivileged user, and its entrypoint must start as root to rewrite its configuration (users.properties, credentials.properties, activemq.xml) to replace the built-in default credentials and enable broker authentication; the broker therefore runs as root (user 0:0) exactly as upstream ships it.

## Licence

Upstream licence: Apache-2.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: this package makes no third-party API calls and sends no analytics or telemetry, and no network connector to another broker is configured. Only the web console port is published; the broker transport ports (OpenWire 61616, AMQP 5672, STOMP 61613, MQTT 1883, WebSocket 61614) and JMX 1099 are not published. The image's default credentials are replaced by a random admin password generated into admin-credentials.txt in the app data folder; anonymous broker access is disabled. Plain HTTP, trusted LAN only, never expose it to the internet.
