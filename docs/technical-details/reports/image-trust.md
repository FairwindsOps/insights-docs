---
meta:
  - name: title
    content: Image Trust and Fairwinds Insights
  - name: description
    content: Image Trust verifies Cosign signatures on container images running in the cluster and uploads the results to Fairwinds Insights.
  - name: keywords
    content: Fairwinds Insights, Cosign, image trust, image signing, Kubernetes
---

# Image Trust

Image Trust discovers container images running in the cluster, resolves tags to digests, and verifies [Cosign](https://docs.sigstore.dev/cosign/overview/) signatures. Unsigned or untrusted images become Action Items. Allowlisted images are listed in the report and do not generate findings.

The full values reference is in the [insights-agent chart README](https://github.com/FairwindsOps/charts/blob/master/stable/insights-agent/README.md).

## Setup

Image Trust is off by default. Keyless verification needs at least one of `trustedIssuers`, `trustedSubjects`, or `trustedSubjectRegexps`. With both an issuer and a subject set, a signer must match both.

```yaml
image-trust:
  enabled: true
  modes:
    - cosign-keyless
  modePolicy: any
  trustedIssuers:
    - https://token.actions.githubusercontent.com
  trustedSubjectRegexps:
    - "^https://github.com/my-org/.+"
```

`modePolicy: any` accepts an image when one mode succeeds. `all` requires every mode.

Keyed verification uses a public key instead of an OIDC identity. Mount the key from a Secret, or set `publicKeys.refs` to an `https://` or KMS URI (`gcpkms://`, `awskms://`, `azurekms://`). Set `ignoreTlog: true` for signatures that were not uploaded to Rekor.

```yaml
image-trust:
  enabled: true
  modes:
    - cosign-key
  ignoreTlog: true
  publicKeys:
    secretName: image-trust-public-keys
```

Attestations (`cosign-attestation-keyless` and `cosign-attestation-key`) are added when `attestations.enabled` is true or `attestations.types` is set (for example `slsaprovenance1`, `spdxjson`, `cyclonedx`). Any one configured type satisfies the check. The report records the predicate type, not the attestation body.

## Allowlists

Glob patterns in `imageAllowlist`, `registryAllowlist`, and `signerAllowlist` skip findings. `signerAllowlist` matches an issuer, a subject, or `issuer|subject`.

## Private registries

Discovery uses pod status and does not need registry credentials. Verification fetches signatures from the registry, and workload `imagePullSecrets` are not reused. Set `privateImages.registryAuthsSecret` to a Secret whose JSON lists hosts, or `privateImages.dockerConfigSecret` to a `config.json`. Keyless checks also need outbound access to Sigstore (Fulcio, Rekor, and TUF). For an internal Sigstore, set `sigstore.env` (`FULCIO_URL`, `REKOR_URL`) or `sigstore.envFileSecret`.

## Report

Each image is one of `verified`, `unsigned`, `signed_untrusted`, `verification_error`, or `unknown`. The report also includes a `summary` of those counts and a `policy` snapshot of the allowlists used for that scan.
