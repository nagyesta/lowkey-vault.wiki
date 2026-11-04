# Key types and protection methods

Lowkey Vault supports the full list of key types supported by [Azure Key Vault](https://docs.microsoft.com/en-us/azure/key-vault/keys/about-keys#key-types-and-protection-methods) although [not all algorithms](https://docs.microsoft.com/en-us/azure/key-vault/keys/about-keys-details) are supported for them in crypto operations.

| Key type     | Software protected | Simulated HSM | Encrypt/Decrypt algorithms | Sign/Verify algorithms |
| ------------ | ------------------ | ------------- | -------------------------- | ---------------------- |
| RSA 2k       | ✅ | ✅ | RSA1_5, RSA-OAEP, RSA-OAEP-256 | PS256, PS384, PS512, RS256, RS384, RS512 |
| RSA 3k       | ✅ | ✅ | RSA1_5, RSA-OAEP, RSA-OAEP-256 | PS256, PS384, PS512, RS256, RS384, RS512 |
| RSA 4k       | ✅ | ✅ | RSA1_5, RSA-OAEP, RSA-OAEP-256 | PS256, PS384, PS512, RS256, RS384, RS512 |
| EC P-256     | ✅ | ✅ | ❌ | ES256  |
| EC P-256K    | ✅ | ✅ | ❌ | ES256K | 
| EC P-384     | ✅ | ✅ | ❌ | ES384  |
| EC P-512     | ✅ | ✅ | ❌ | ES512  |
| AES 128      | ❌ | ✅ | AES-CBC, AES-CBC Pad | ❌ |
| AES 192      | ❌ | ✅ | AES-CBC, AES-CBC Pad | ❌ |
| AES 256      | ❌ | ✅ | AES-CBC, AES-CBC Pad | ❌ |

# Key APIs

Please see the following table for the list of supported key APIs.

| Endpoint            | Azure REST API reference | API version supported | Notes                      |
| ------------------- | ------------------------ | --------------------- | -------------------------- |
| Create key          | [link](https://docs.microsoft.com/en-us/rest/api/keyvault/keys/create-key/create-key) | `7.2`, `7.3`, `7.4`, `7.5`, `7.6`, `2025-07-01`, `2026-04-01` | |
| Get key versions    | [link](https://docs.microsoft.com/en-us/rest/api/keyvault/keys/get-key-versions/get-key-versions) | `7.2`, `7.3`, `7.4`, `7.5`, `7.6`, `2025-07-01`, `2026-04-01` | |
| Get key             | [link](https://docs.microsoft.com/en-us/rest/api/keyvault/keys/get-key/get-key) | `7.2`, `7.3`, `7.4`, `7.5`, `7.6`, `2025-07-01`, `2026-04-01` | |
| Get keys            | [link](https://docs.microsoft.com/en-us/rest/api/keyvault/keys/get-keys/get-keys) | `7.2`, `7.3`, `7.4`, `7.5`, `7.6`, `2025-07-01`, `2026-04-01` | List keys |
| Update key          | [link](https://docs.microsoft.com/en-us/rest/api/keyvault/keys/update-key/update-key) | `7.2`, `7.3`, `7.4`, `7.5`, `7.6`, `2025-07-01`, `2026-04-01` | |
| Delete key          | [link](https://docs.microsoft.com/en-us/rest/api/keyvault/keys/delete-key/delete-key) | `7.2`, `7.3`, `7.4`, `7.5`, `7.6`, `2025-07-01`, `2026-04-01` | |
| Get deleted key     | [link](https://docs.microsoft.com/en-us/rest/api/keyvault/keys/get-deleted-key/get-deleted-key) | `7.2`, `7.3`, `7.4`, `7.5`, `7.6`, `2025-07-01`, `2026-04-01` | |
| Get deleted keys    | [link](https://docs.microsoft.com/en-us/rest/api/keyvault/keys/get-deleted-keys/get-deleted-keys) | `7.2`, `7.3`, `7.4`, `7.5`, `7.6`, `2025-07-01`, `2026-04-01` | List deleted keys |
| Purge deleted key   | [link](https://docs.microsoft.com/en-us/rest/api/keyvault/keys/purge-deleted-key/purge-deleted-key) | `7.2`, `7.3`, `7.4`, `7.5`, `7.6`, `2025-07-01`, `2026-04-01` | Since `v0.11.0` |
| Recover deleted key | [link](https://docs.microsoft.com/en-us/rest/api/keyvault/keys/recover-deleted-key/recover-deleted-key) | `7.2`, `7.3`, `7.4`, `7.5`, `7.6`, `2025-07-01`, `2026-04-01` | |
| Encrypt             | [link](https://docs.microsoft.com/en-us/rest/api/keyvault/keys/encrypt/encrypt) | `7.2`, `7.3`, `7.4`, `7.5`, `7.6`, `2025-07-01`, `2026-04-01` | |
| Wrap Key            | [link](https://docs.microsoft.com/en-us/rest/api/keyvault/keys/wrap-key/wrap-key) | `7.2`, `7.3`, `7.4`, `7.5`, `7.6`, `2025-07-01`, `2026-04-01` | |
| Decrypt             | [link](https://docs.microsoft.com/en-us/rest/api/keyvault/keys/decrypt/decrypt) | `7.2`, `7.3`, `7.4`, `7.5`, `7.6`, `2025-07-01`, `2026-04-01` | |
| Unwrap Key          | [link](https://docs.microsoft.com/en-us/rest/api/keyvault/keys/unwrap-key/unwrap-key) | `7.2`, `7.3`, `7.4`, `7.5`, `7.6`, `2025-07-01`, `2026-04-01` | |
| Sign                | [link](https://docs.microsoft.com/en-us/rest/api/keyvault/keys/sign/sign) | `7.2`, `7.3`, `7.4`, `7.5`, `7.6`, `2025-07-01`, `2026-04-01` | Since `v0.8.0` |
| Verify              | [link](https://docs.microsoft.com/en-us/rest/api/keyvault/keys/verify/verify) | `7.2`, `7.3`, `7.4`, `7.5`, `7.6`, `2025-07-01`, `2026-04-01` | Since `v0.8.0` |
| Import key          | [link](https://docs.microsoft.com/en-us/rest/api/keyvault/keys/import-key/import-key) | `7.2`, `7.3`, `7.4`, `7.5`, `7.6`, `2025-07-01`, `2026-04-01` | Since `v0.9.0` |
| Restore key         | [link](https://docs.microsoft.com/en-us/rest/api/keyvault/keys/restore-key/restore-key) | `7.2`, `7.3`, `7.4`, `7.5`, `7.6`, `2025-07-01`, `2026-04-01` | Since `v1.0.0` |
| Backup key          | [link](https://docs.microsoft.com/en-us/rest/api/keyvault/keys/backup-key/backup-key) | `7.2`, `7.3`, `7.4`, `7.5`, `7.6`, `2025-07-01`, `2026-04-01` | Since `v1.0.0` |
| Get key rotation policy | [link](https://docs.microsoft.com/en-us/rest/api/keyvault/keys/get-key-rotation-policy/get-key-rotation-policy) | `7.3`, `7.4`, `7.5`, `7.6`, `2025-07-01`, `2026-04-01` | Since `v1.7.0` |
| Get random bytes    | [link](https://docs.microsoft.com/en-us/rest/api/keyvault/keys/get-random-bytes/get-random-bytes) | `7.3`, `7.4`, `7.5`, `7.6`, `2025-07-01`, `2026-04-01` | Since `v1.5.0` |
| Rotate key          | [link](https://docs.microsoft.com/en-us/rest/api/keyvault/keys/rotate-key/rotate-key) | `7.3`, `7.4`, `7.5`, `7.6`, `2025-07-01`, `2026-04-01` | Since `v1.6.0` |
| Update key rotation policy | [link](https://docs.microsoft.com/en-us/rest/api/keyvault/keys/update-key-rotation-policy/update-key-rotation-policy) | `7.3`, `7.4`, `7.5`, `7.6`, `2025-07-01`, `2026-04-01` | Since `v1.7.0` |
| Release (key)       | [link](https://docs.microsoft.com/en-us/rest/api/keyvault/keys/release/release) | ❌ | :heavy_minus_sign: Not planned in MVP |

*Basic support of API version `7.3` was added in `v1.3.0`.

*Basic support of API version `7.4` was added in `v2.1.0`.

*Basic support of API version `7.5` was added in `v2.3.0`.

*Basic support of API version `7.6` was added in `v3.2.0`.

*Support of API version `2025-07-01` was added in `v7.3.0`.

*Support of API version `2026-04-01` was added in `v7.4.0`.