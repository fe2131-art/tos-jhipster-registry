# jhipster-registry for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for jhipster-registry v7.5.0,
packaged unmodified from the official upstream Docker image.
Official site: https://www.jhipster.tech/
Help / documentation: https://www.jhipster.tech/jhipster-registry/
Source repository: https://github.com/fe2131-art/tos-jhipster-registry
Publisher: fe2131-art

## Package contents

The submitted package (`jhipster-registry-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `jhipster-registry-fe2131art.lang`, `jhipster-registry-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-jhipster-registry#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the Apache-2.0 licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-jhipster-registry (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: by default this package makes no third-party API calls and sends no analytics or telemetry; the upstream sample Git configuration repository and HashiCorp Vault backend are disabled in favour of local files in the app data folder, and OAuth2/OIDC sign-in is off. Only if you edit the configuration to enable a Git, Vault or OIDC provider will it contact the servers you specify, sending the requests and credentials that provider requires. Root-start exemption: the entrypoint wrapper must generate the random admin password and JWT secret in the app data folder and hand /data to uid 1000 so the configuration files can be written, then drops to user 1000 with setpriv for JHipster Registry itself

## Licence

Upstream licence: Apache-2.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: by default this package makes no third-party API calls and sends no analytics or telemetry; the upstream sample Git configuration repository and HashiCorp Vault backend are disabled in favour of local files in the app data folder, and OAuth2/OIDC sign-in is off. Only if you edit the configuration to enable a Git, Vault or OIDC provider will it contact the servers you specify, sending the requests and credentials that provider requires.
