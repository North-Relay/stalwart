# Reviewed dependency patches

These copies preserve the existing Azure, Zenoh compression and custom telemetry interfaces while removing the versions in the five open GitHub Dependabot alerts observed on 6 September 2026. They are temporary maintenance patches, not a claim that the entire workspace has no advisories.

| Package | Registry archive SHA-256 | Local changes |
|---|---|---|
| opentelemetry_sdk 0.32.1 | `9b59f80e1ac4d5ff7a2db8fb6c80badb7f0f3f858211fba08dd9aaec750894f9` | Apply the existing Stalwart fork's public metric constructors and `SdkLogRecord::new` visibility patch (`stalwartlabs/opentelemetry-rust` commit `f32f79ee7f0c7c5403f20d878fa05f3181fbfeb0`) to the patched upstream SDK. The 8192-byte/64-member baggage limits remain intact. |
| http-types 2.12.0 | `6e9b187a72d63adbfba487f48095306ac823049cb504ee195541e91c7775f5ad` | Change the normalized Cargo.toml rand requirement from 0.7.3 to 0.8.7. Existing trace-ID generation uses compatible `thread_rng().gen()` calls. This is an Azure SDK transitive dependency. |
| zenoh-transport 1.10.0 | `fc431ec1c066d7047c601ae4b4d4a359882c5464cd9c4ff3fe905ff6e10017af` | Change the normalized Cargo.toml lz4_flex requirement from 0.10.0 to 0.14.0. Retain the negotiated compressed transport and validate block compression/decompression round trips. |

Cargo downloaded and verified the registry archives before these copies were made. Upstream license files, source headers and VCS metadata are retained. `Cargo.toml.orig` records the original published manifest; the normalized `Cargo.toml` is the patched manifest Cargo actually consumes. Package-local lockfiles and cache markers are omitted: the repository root `Cargo.lock` is the authoritative workspace resolution.

Remove a patch when its maintained upstream dependency supports the required API and patched transitive versions. Do not edit registry cache copies, silently change crate versions, ignore advisories, or regenerate the workspace lockfile without reviewing changes. The unreferenced `fast-float` dependency was removed from utils rather than replaced; no Rust source references it.

## Validation and remaining advisories

The new CI resolves the committed lockfile, checks the server with Azure and Zenoh enabled, runs telemetry baggage, trace-ID and compressed transport tests, and retains the complete RustSec report. Its final gate fails when the audit fails even though compatibility checks are allowed to run first. No deployment or release is configured by this workflow.

The deeper local RustSec audit found six vulnerability instances beyond the five GitHub alerts addressed here:

- `RUSTSEC-2026-0275`: legacy azure_core 0.21 logs authorization headers; its supported replacement has a different API.
- `RUSTSEC-2026-0194` and `RUSTSEC-2026-0195`: quick-xml 0.31 and 0.38 (four instances) enter through optional storage dependencies. The direct DAV/autoconfiguration parsers already use 0.41.
- `RUSTSEC-2023-0071`: rsa 0.9.10 has no patched release listed. Replacing its cryptography/provider use requires a separate compatibility review; merely relabeling or hiding it is not remediation.

RustSec also reports unmaintained bincode, instant, paste and rustls-pemfile dependencies. These are tracked separately from vulnerability instances. No advisory is dismissed or added to an ignore list. Confirm the deployed fork/features before deciding on storage/provider migrations, and retain this PR as draft while validation or remaining security work is incomplete.
