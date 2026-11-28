# skill-attestation-demo

A test repository for [mago-ski](https://github.com/mago-foundation/mago-ski) 0.5.0 (pre-release). On every push to `main`, the workflow checks the Skill in `skills/` and signs a published-by attestation for its exact bytes with this repository's GitHub identity (keyless Sigstore, public transparency log).

The attestation says who published these bytes. It does not say the Skill is safe.

Verify it yourself:

```sh
mago-ski attestation verify skills/weather-lookup --bundle BUNDLE --trusted-root trusted_root.json --cosign ./cosign --repo pjy010218/skill-attestation-demo
```
