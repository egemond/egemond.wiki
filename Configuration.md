Egemond is configured using environment variables. These can be either defined directly in your runtime environment or using a `.env` file.

## Required configuration
| **Variable** | **Description** | **Default value** |
| ------------ | --------------- | ----------------- |
| `DB_CONNECTION_STRING` | The connection string for MongoDB database. | - |
| `JWT_SECRET` | A secret string used to sign JWT tokens that are used for authentication. | - |

## Optional configuration
| **Variable** | **Description** | **Default value** |
| ------------ | --------------- | ----------------- |
| `ENVIRONMENT` | Can be set to `development` or `production`. If set to `production`, the Same Origin Policy will be enforced. | `production` |
| `ENABLE_SIGNUP` | Whether or not to allow signing up. | `false` |
| `MASTER_PASSWORD` | A password that must be entered when signing up. It is used to prevent unauthorized sign ups. Required when `ENABLE_SIGNUP` is set to `true`. | - |
| `TOTP_ALGORITHM` | Hashing algorithm for two-factor authentication. | `SHA1` |
| `AZURE_DOCUMENT_INTELLIGENCE_KEY` | Azure Document Intelligence key. | `null` |
| `OPENAI_KEY` | Open AI API key. | `null` |