# OSCAL Component Definition and Profile

## What This Is

This lab introduces OSCAL (Open Security Controls Assessment Language), the NIST standard for machine-readable security documentation. It produces two OSCAL documents: a Component Definition that describes how the compliant-s3 Terraform module implements four NIST 800-53 Rev 5 controls, and a Profile that selects those four controls from the full NIST catalog. Evidence URIs in the component definition point directly to signed bundles in the Lab 4.4 vault, completing a verifiable chain from control requirement to implementation statement to cryptographic proof.

## Why This Matters

In a traditional FedRAMP package, a GRC engineer writes a Word document saying "we encrypt S3 buckets." An assessor reads it, asks for screenshots, and decides whether to trust it. The entire process depends on people.

With OSCAL, the same claim is machine-readable JSON. An assessor's tool reads the component definition, follows the `source` pointer to the NIST catalog to confirm SC-28 is a real control with specific requirements, reads the `terraform-resource` property naming the exact Terraform resource that enforces it, follows the `links[rel=evidence].href` to the vault, downloads the bundle, and runs `verify-evidence.sh`. The result is `CHAIN INTACT` or it isn't. No one has to be in the room.

This is the difference between compliance documentation and engineered assurance.

## OSCAL Document Structure

### Component Definition (`component-definitions/compliant-s3-v1/`)

Describes the compliant-s3 Terraform module and its control implementations:

| Control | What it claims | Terraform resource |
|---|---|---|
| SC-28 | AES-256 encryption hardcoded, non-overridable | `aws_s3_bucket_server_side_encryption_configuration.primary` |
| AC-3 | All four public access block flags forced to true | `aws_s3_bucket_public_access_block.primary` |
| AU-3 | Access logging enabled, routes to dedicated log bucket | `aws_s3_bucket_logging.primary` |
| CM-6 | Required compliance tags enforced on all resources | `aws_s3_bucket.primary` |

Each `implemented-requirement` includes:
- `props` with `implementation-status: implemented` and the exact Terraform resource
- `links[rel=evidence]` pointing to a signed bundle in the Lab 4.4 vault

### Profile (`profiles/cge-p-minimum/`)

Selects SC-28, AC-3, AU-3, and CM-6 from the full NIST 800-53 Rev 5 catalog. The `imports.href` points to the NIST-published catalog on GitHub. `merge.as-is` preserves control text exactly as written in the catalog.

### Resolved Catalog (`catalogs/cge-p-minimum-resolved/`)

Produced by `trestle author profile-resolve`. Trestle fetched the full 10MB NIST catalog, applied the four-control selection, and wrote a 68KB resolved catalog containing only those four controls with their full text. This is what an SSP would import as its control baseline.

## Verification Results

```
trestle validate -f component-definitions/compliant-s3-v1/component-definition.json
VALID: ...passed the Validator to confirm the model passes all registered validation tests.

trestle validate -f profiles/cge-p-minimum/profile.json
VALID: ...passed the Validator to confirm the model passes all registered validation tests.
```

### Evidence Traversal

Starting at `sc-28` in the component definition, following `links[rel=evidence].href` to the vault, and running Lab 4.4's verify script:

```
=== 1. Integrity (SHA-256) ===
  OK (b126b6bc3ef8966f8d5148bf00f041af0cf29c82856a05bb34452c7a4ca13674)

=== 2. Authenticity + timestamp (Cosign + Sigstore Rekor) ===
Verified OK
  OK (Cosign verified, Rekor entry exists)

=== 3. Preservation (Object Lock retention) ===
  FAIL: retention expired (2026-06-08T16:16:08.393000+00:00)
```

Checks 1 and 2 pass: the bundle is unmodified and was produced by the GitHub Actions workflow. Check 3 shows the 1-day GOVERNANCE mode lock expired, which is expected in a lab environment. In production this would be COMPLIANCE mode with a 3-6 year retention period.

## How to Reproduce

**Prerequisites:** Python >= 3.10, `pip install compliance-trestle`.

**1. Init the workspace:**
```bash
mkdir lab-6-1 && cd lab-6-1
trestle init
```

**2. Create and populate the component definition:**
```bash
trestle create -t component-definition -o compliant-s3-v1 -x json
# Replace the skeleton with component-definitions/compliant-s3-v1/component-definition.json
# Generate UUIDs with: python3 -c "import uuid; print(uuid.uuid4())"
trestle validate -f component-definitions/compliant-s3-v1/component-definition.json
```

**3. Create and populate the profile:**
```bash
trestle create -t profile -o cge-p-minimum -x json
# Replace the skeleton with profiles/cge-p-minimum/profile.json
trestle validate -f profiles/cge-p-minimum/profile.json
```

**4. Resolve the profile:**
```bash
trestle author profile-resolve -n cge-p-minimum -o cge-p-minimum-resolved
```

**5. Capture evidence:**
```bash
trestle validate -f component-definitions/compliant-s3-v1/component-definition.json > evidence/lab-6-1/trestle-validate.txt
trestle validate -f profiles/cge-p-minimum/profile.json >> evidence/lab-6-1/trestle-validate.txt
```

**Cleanup:** OSCAL is JSON in your repo. Nothing was deployed to the cloud.
