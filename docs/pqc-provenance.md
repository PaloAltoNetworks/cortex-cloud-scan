# Hybrid Post-Quantum Release Provenance (Sigweld)

To protect `PaloAltoNetworks/cortex-cloud-scan` release artifacts (`action.yml`, `README.md`, `QUICKSTART.md`) against classical signature compromise and supply-chain tampering, maintainers can attach hybrid `Ed25519 + ML-DSA-65` (NIST FIPS 204) provenance with [Sigweld](https://github.com/javier20dev25/sigweld).

```sh
npx sigweld init --dir .sigweld --lineage cortex-cloud-scan
npx sigweld sign release-manifest.json --config .sigweld/sigweld.config.json --freshness --ttl 300 --audience cortex-cloud-scan-release
npx sigweld verify release-manifest.json --enforce --config .sigweld/sigweld.config.json
```
