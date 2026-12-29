# skill-attestation-demo

A public demonstration repository for [mago-ski](https://github.com/mago-foundation/mago-ski) **0.6.0** (`mago.skill-tree/v3`, `mago.observed-profile/v2`, `published-by/v1`, and `scanned-by/v1`).

On every push to `main`, two separate workflows run:

1. **`.github/workflows/publish-skills.yml`** — runs pure `mago-foundation/skill-publish@v0.6.0` (single runtime dependency `yaml`, zero scanner code) and signs a [`published-by/v1`](https://magofoundation.dev/attestation/published-by/v1/) attestation for `skills/weather-lookup` with this repository's GitHub identity (keyless Sigstore, public transparency log).
2. **`.github/workflows/scan-attest-skills.yml`** — isolates NVIDIA SkillSpector `2.14.0` (`--no-llm --format json`) in a read-only job (`contents: read`, no OIDC token), then signs a decoupled [`scanned-by/v1`](https://magofoundation.dev/attestation/scanned-by/v1/) attestation bound to the exact same `mago.skill-tree/v3` digest via `mago-foundation/mago-ski/scan-attest@v0.6.0`.

Neither attestation says a Skill is safe: `published-by/v1` proves which repository published exact bytes, and `scanned-by/v1` records which static scanner reported which verbatim output for those exact bytes. (Referencing SkillSpector is factual interoperability only; no affiliation or endorsement by NVIDIA.)

## Verify on Linux, macOS, or Windows

Requires Node.js 22.23.4+, 24.22.1+, or 26.12.1+. On Windows, check out with `git config core.autocrlf false` so raw bytes match.

Verify **who published** `skills/weather-lookup` (`published-by/v1`):

```sh
npx @mago-foundation/mago-ski@0.6.0 attestation verify skills/weather-lookup \
  --repo pjy010218/skill-attestation-demo
```

Verify the **external static scan** bound to the same bytes (`scanned-by/v1`):

```sh
npx @mago-foundation/mago-ski@0.6.0 attestation verify skills/weather-lookup \
  --type scanned-by \
  --scanner skillspector \
  --repo pjy010218/skill-attestation-demo
```
