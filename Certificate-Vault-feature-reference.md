# Certificate types

Lowkey Vault provides support for self-signed certificates using `RSA` and `EC` keys simulating software or hardware protection.

# Certificate APIs

Please see the following table for the list of supported key APIs.

| Endpoint            | Azure REST API reference | API version supported | Notes                      |
| ------------------- | ------------------------ | --------------------- | -------------------------- |
| Backup certificate           | [link](https://learn.microsoft.com/en-us/rest/api/keyvault/certificates/backup-certificate/backup-certificate) | `7.3`, `7.4`, `7.5`, `7.6`, `2025-07-01`, `2026-04-01` | Since `v1.26.0` |
| Create certificate           | [link](https://learn.microsoft.com/en-us/rest/api/keyvault/certificates/create-certificate/create-certificate) | `7.3`, `7.4`, `7.5`, `7.6`, `2025-07-01`, `2026-04-01` | Since `v1.14.0` |
| Delete certificate           | [link](https://learn.microsoft.com/en-us/rest/api/keyvault/certificates/delete-certificate/delete-certificate) | `7.3`, `7.4`, `7.5`, `7.6`, `2025-07-01`, `2026-04-01` | Since `v1.19.0` |
| Delete certificate contacts  | [link](https://learn.microsoft.com/en-us/rest/api/keyvault/certificates/delete-certificate-contacts/delete-certificate-contacts) | ❌| :heavy_minus_sign: Not planned in MVP |
| Delete certificate issuer    | [link](https://learn.microsoft.com/en-us/rest/api/keyvault/certificates/delete-certificate-issuer/delete-certificate-issuer) | ❌| :heavy_minus_sign: Not planned in MVP |
| Delete certificate operation | [link](https://learn.microsoft.com/en-us/rest/api/keyvault/certificates/delete-certificate-operation/delete-certificate-operation) | `7.3`, `7.4`, `7.5`, `7.6`, `2025-07-01`, `2026-04-01` | Since `v1.19.0` |
| Get certificate              | [link](https://learn.microsoft.com/en-us/rest/api/keyvault/certificates/get-certificate/get-certificate) | `7.3`, `7.4`, `7.5`, `7.6`, `2025-07-01`, `2026-04-01` | Since `v1.14.0` |
| Get certificate contacts     | [link](https://learn.microsoft.com/en-us/rest/api/keyvault/certificates/get-certificate-contacts/get-certificate-contacts) | ❌| :heavy_minus_sign: Not planned in MVP |
| Get certificate issuer       | [link](https://learn.microsoft.com/en-us/rest/api/keyvault/certificates/get-certificate-issuer/get-certificate-issuer) | ❌| :heavy_minus_sign: Not planned in MVP |
| Get certificate issuers      | [link](https://learn.microsoft.com/en-us/rest/api/keyvault/certificates/get-certificate-issuers/get-certificate-issuers) | ❌| :heavy_minus_sign: Not planned in MVP |
| Get certificate operation    | [link](https://learn.microsoft.com/en-us/rest/api/keyvault/certificates/get-certificate-operation/get-certificate-operation) | `7.3`, `7.4`, `7.5`, `7.6`, `2025-07-01`, `2026-04-01` | Since `v1.14.0` |
| Get certificate policy       | [link](https://learn.microsoft.com/en-us/rest/api/keyvault/certificates/get-certificate-policy/get-certificate-policy) | `7.3`, `7.4`, `7.5`, `7.6`, `2025-07-01`, `2026-04-01` | Since `v1.17.0` |
| Get certificate versions     | [link](https://learn.microsoft.com/en-us/rest/api/keyvault/certificates/get-certificate-versions/get-certificate-versions) | `7.3`, `7.4`, `7.5`, `7.6`, `2025-07-01`, `2026-04-01` | Since `v1.16.0` |
| Get certificates             | [link](https://learn.microsoft.com/en-us/rest/api/keyvault/certificates/get-certificates/get-certificates) | `7.3`, `7.4`, `7.5`, `7.6`, `2025-07-01`, `2026-04-01` | Since `v1.16.0` |
| Get deleted certificate      | [link](https://learn.microsoft.com/en-us/rest/api/keyvault/certificates/get-deleted-certificate/get-deleted-certificate) | `7.3`, `7.4`, `7.5`, `7.6`, `2025-07-01`, `2026-04-01` | Since `v1.19.0` |
| Get deleted certificates     | [link](https://learn.microsoft.com/en-us/rest/api/keyvault/certificates/get-deleted-certificates/get-deleted-certificates) | `7.3`, `7.4`, `7.5`, `7.6`, `2025-07-01`, `2026-04-01` | Since `v1.19.0` |
| Import certificate           | [link](https://learn.microsoft.com/en-us/rest/api/keyvault/certificates/import-certificate/import-certificate) | `7.3`, `7.4`, `7.5`, `7.6`, `2025-07-01`, `2026-04-01` | Since `v1.15.0` |
| Merge certificate            | [link](https://learn.microsoft.com/en-us/rest/api/keyvault/certificates/merge-certificate/merge-certificate) | ❌| :heavy_minus_sign: Not planned in MVP |
| Purge deleted certificate    | [link](https://learn.microsoft.com/en-us/rest/api/keyvault/certificates/purge-deleted-certificate/purge-deleted-certificate) | `7.3`, `7.4`, `7.5`, `7.6`, `2025-07-01`, `2026-04-01` | Since `v1.19.0` |
| Recover deleted certificate  | [link](https://learn.microsoft.com/en-us/rest/api/keyvault/certificates/recover-deleted-certificate/recover-deleted-certificate) | `7.3`, `7.4`, `7.5`, `7.6`, `2025-07-01`, `2026-04-01` | Since `v1.19.0` |
| Restore certificate          | [link](https://learn.microsoft.com/en-us/rest/api/keyvault/certificates/restore-certificate/restore-certificate) | `7.3`, `7.4`, `7.5`, `7.6`, `2025-07-01`, `2026-04-01` | Since `v1.26.0` |
| Set certificate contacts     | [link](https://learn.microsoft.com/en-us/rest/api/keyvault/certificates/set-certificate-contacts/set-certificate-contacts) | ❌| :heavy_minus_sign: Not planned in MVP |
| Set certificate issuer       | [link](https://learn.microsoft.com/en-us/rest/api/keyvault/certificates/set-certificate-issuer/set-certificate-issuer) | ❌| :heavy_minus_sign: Not planned in MVP |
| Update certificate           | [link](https://learn.microsoft.com/en-us/rest/api/keyvault/certificates/update-certificate/update-certificate) | `7.3`, `7.4`, `7.5`, `7.6`, `2025-07-01`, `2026-04-01` | Since `v1.25.0` |
| Update certificate issuer    | [link](https://learn.microsoft.com/en-us/rest/api/keyvault/certificates/update-certificate-issuer/update-certificate-issuer) | ❌| :heavy_minus_sign: Not planned in MVP |
| Update certificate operation | [link](https://learn.microsoft.com/en-us/rest/api/keyvault/certificates/update-certificate-operation/update-certificate-operation) | ❌| :heavy_minus_sign: Not planned in MVP |
| Update certificate policy    | [link](https://learn.microsoft.com/en-us/rest/api/keyvault/certificates/update-certificate-policy/update-certificate-policy) | `7.3`, `7.4`, `7.5`, `7.6`, `2025-07-01`, `2026-04-01` | Since `v1.25.0` |

### Note
In case you need an API endpoint that is not implemented as it was not planned for the MVP, please reach out and let me know more about your use-case!

*Support of API version `7.4` was added in `v2.1.0`.

*Support of API version `7.5` was added in `v2.3.0`.

*Support of API version `7.6` was added in `v3.2.0`.

*Support of API version `2025-07-01` was added in `v7.3.0`.

*Support of API version `2026-04-01` was added in `v7.4.0`.