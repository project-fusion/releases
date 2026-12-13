# Releases

Downloads and update files for Fusion's apps.

- **Releases** hold each version's files, tagged by product and version, such
  as `hartley-v0.2.0`. A published release never changes.
- **The `channels` branch** holds each product's signed update manifests, by
  channel and target, such as `hartley/stable/darwin-aarch64.json`.
- **updates.fusion.dev** serves the `channels` branch at
  `/v1/<product>/<channel>/<target>-<arch>.json` (`vercel.json`), so an
  installed app asks an address Fusion owns, never a host this repository
  happens to use.
