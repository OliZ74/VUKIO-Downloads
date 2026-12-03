# VUKIO Downloads

Portable Windows builds of VUKIO and YUKIO SensorDeck, signed update manifests and matching source archives.

Download the current packages from [Releases](https://github.com/OliZ74/VUKIO-Downloads/releases/latest). Install 0.27.4 manually once to enable this update channel. Future published versions are offered by the app with a Yes/No confirmation. Updates are verified and activated on the next launch; keep the original installation folder as the launcher and fallback.

The Windows updater validates Ed25519 metadata, package size and SHA-256, archive paths and startup confirmation. It does not update during a running application session. Linux auto-installation is not implemented.

Each release contains matching Sources assets, a German/English changelog and test report. Upstream source archives include public cryptographic test fixtures; verification evidence is provided. No personal accounts, profiles or signing keys are included.

Sigstore checksum signatures are separate from Windows Authenticode. Check the release test report for actual coverage and limitations.
