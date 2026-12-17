# NEOXZ documentation claims and technical-validation review

Review date: 2026-12-18
Reviewed branch: `main`
Scope: public-facing Mintlify source pages. This is a documentation/source review, not an independent audit of production infrastructure.

## Publication blockers

### 1. DSS terminology conflicts with the founder-defined expansion
The public pages expand DSS as “Discrete Sovereign Settlement.” The founder-defined expansion in the project context is **Digital Signature Sovereignty**. Resolve the canonical expansion against the actual invention disclosure and any filed application before further publication. Do not silently change patent claim text without legal review.

### 2. Absolute security and performance statements are not substantiated in the reviewed pages
The DSS overview states that the attack combination is “effectively unachievable” and claims an attack-cost multiplier of 25 million times. It also states that interactive credentials are eliminated. These claims need a defined threat model, adversary capabilities, independent penetration testing, false-accept/false-reject results, recovery-abuse testing and a reproducible comparison baseline. Replace absolutes with scoped design goals or measured results accompanied by methodology.

### 3. Energy savings claims need reproducible measurement boundaries
The DSS overview and introduction publish 92.1% and 70% energy savings. The reviewed pages do not provide enough reproducible information to reconcile the figures. Publish the workload, device/network/server boundary, measurement instruments, sample size, baseline, security-equivalence criteria, confidence interval and calculation. Until then, label the values as internal estimates or remove them from headline claims.

### 4. Three-second background handshake is not a universal mobile guarantee
The docs describe a handshake every three seconds. iOS and Android background execution is subject to operating-system scheduling and throttling. Describe the interval as a target for supported active-session conditions unless device/OS tests establish otherwise. Do not promise a universal background cadence.

### 5. Contact and location vectors raise privacy and reliability issues
Communication frequency and location can be unavailable, spoofed, inaccurate, or sensitive. Absence of communication must not be treated as proof of impersonation. Define consent, data minimization, retention, on-device processing, uncertainty handling, accessibility exceptions, and non-punitive fallback authentication. Device-held cryptographic keys and hardware attestation should remain distinct from behavioral context signals.

### 6. Quickstart sample response is dated and presented as guaranteed success
The quickstart includes a hard-coded June 2024 timestamp and says an empty resource array means authentication “worked perfectly.” Make the response explicitly illustrative, use a placeholder timestamp, and explain that only a real response from the configured API confirms connectivity and authentication.

### 7. Production and third-party verification language needs precision
The introduction calls the platform independently attested, globally operational, SEC-grade and production-proven, and lists external vendor services and backend counts. Link each claim to an evidence record that states issuer, date, scope, methodology and verification status. A NEOXZ-generated telemetry export is an operator record, not automatically an independent audit or regulatory certification. Do not imply endorsement by IBM, Google, Microsoft, or another provider without their written confirmation.

## Recommended editorial policy

- Separate **design intent**, **implemented behavior**, **operator-reported telemetry**, **independently tested results**, and **third-party certification**.
- Attach dates, test conditions, denominators and evidence links to quantitative claims.
- Use “supports,” “is designed to,” or “target” for unvalidated capabilities.
- Reserve “verified,” “certified,” “audited,” “production,” and “zero-interception” for claims with defined evidence and an accountable verifier.
- Preserve inventor attribution, but distinguish a draft application from a filed or granted patent.
- Do not publish source code, private keys, secret architecture, customer data, or other trade secrets in validation materials.

## Recommended next step

Reconcile the DSS expansion and patent status with the inventor and patent counsel; then update the overview, introduction, claims reference, telemetry page and quickstart in one coordinated documentation change. Keep verbatim patent claims separate from explanatory marketing copy.
