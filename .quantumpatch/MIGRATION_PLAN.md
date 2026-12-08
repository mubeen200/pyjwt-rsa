# QuantumPatch — Post-Quantum Migration Plan

- **Repository:** https://github.com/mubeen200/pyjwt-rsa
- **Compliance profile:** NIST_PQC · data shelf-life 10 years
- **Quantum readiness:** 34.0 → 52.0

## Wave 1

| | Algorithm | Location | Risk | Target | Tier |
|---|---|---|---|---|---|
| 🔴 | RSA | `jwt_rsa/rsa.py:51` | 88 | ML-KEM-768 (hybrid X25519MLKEM768) | tier_2_review |
| 🟠 | JWT-RS256 | `jwt_rsa/token.py:22` | 72 | ML-DSA-65 (JOSE alg ML-DSA-65) | tier_2_review |
| 🟡 | SHA-1 | `jwt_rsa/rsa.py:49` | 40 | SHA-256 | tier_1_auto |

## Tier-2 proposed patches (human review required — NOT applied)

### RSA → ML-KEM-768 (hybrid X25519MLKEM768) (`jwt_rsa/rsa.py:51`)

RSA key generation for long-lived signing keys; harvest-now-decrypt-later exposure for 10y data shelf-life. Replace with ML-DSA / hybrid.

```diff
--- a/jwt_rsa/rsa.py
+++ b/jwt_rsa/rsa.py
@@ -51 +51 @@
-    key = rsa.generate_private_key(65537, bits)
+    key = mldsa.generate_private_key(ML_DSA_65)
```

### JWT-RS256 → ML-DSA-65 (JOSE alg ML-DSA-65) (`jwt_rsa/token.py:22`)

Default JWT algorithm RS256 is Shor-vulnerable; tokens are short-lived so urgency is moderate.

```diff
-ALGORITHM = 'RS256'
+ALGORITHM = 'ML-DSA-65'  # draft-ietf-cose-dilithium
```

