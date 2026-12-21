# Stage 4 — Authentication and Security

## 1. Objective

Establish secure and reliable authentication between self-hosted n8n and Google Sheets while applying least-privilege access and protecting sensitive credentials.

## 2. Initial Authentication Architecture

The initial implementation used OAuth 2.0 to authorize n8n to retrieve incident records from Google Sheets.

```text
n8n
  |
  v
OAuth 2.0 Credentials
  |
  v
Google Sheets API
  |
  v
Synthetic Incident Spreadsheet
```

## 3. Authentication Incident

The Google Sheets node repeatedly reported the following error:

```text
The credential "Google Sheets account" needs to be reconnected.
```

An OAuth callback attempt also returned:

```text
Error: Unauthorized
```

The credential interface subsequently indicated that the account was connected, but workflow execution continued to encounter authentication problems.

This demonstrated that a successful credential connection indicator does not necessarily prove that an application can successfully execute authenticated API requests.

## 4. Troubleshooting and Findings

The following areas were investigated:

- Google Sheets API configuration.
- OAuth client configuration.
- OAuth consent screen.
- Application publishing status.
- Authorized test users.
- OAuth callback URL.
- n8n credential connection status.
- Docker container logs.

The browser initially accessed n8n through `127.0.0.1`, while the OAuth callback used `localhost`.

The browser access URL was subsequently aligned with the callback hostname.

The Google OAuth application was configured in External Testing mode.

Refresh-token expiration associated with OAuth testing mode was identified as a possible contributor to recurring credential reconnection problems.

The exact root cause of every authentication failure was not conclusively established.

## 5. Authentication Design Decision

A dedicated Google service account was introduced as an alternative to recurring interactive OAuth authentication.

The incident ingestion workflow requires machine-to-machine access rather than continuous interactive user authorization.

A service account provides a dedicated identity for this automated workflow.

## 6. Revised Authentication Architecture

```text
Self-hosted n8n
      |
      v
Dedicated Service Account
      |
      v
Google Sheets API
      |
      v
Viewer Access
      |
      v
Synthetic Incident Spreadsheet
```

## 7. Service Account Configuration

A dedicated service account named `havenbridge-n8n-sheets` was created.

The service account was configured specifically for HavenBridge Phase 2 incident ingestion.

The following security controls were applied:

- Dedicated machine identity.
- No additional Google Cloud project IAM roles assigned.
- Spreadsheet-level Viewer access.
- Restricted general spreadsheet access.
- Service account impersonation disabled in n8n.
- Unnecessary HTTP Request node credential access disabled.

Viewer access is appropriate for reading incident records. Any future requirement to modify Google Sheets must be evaluated separately.

## 8. Credential File Protection

The downloaded service account JSON credential was moved into a restricted local directory outside the Git repository.

```text
~/.config/havenbridge/
└── credentials/
    └── google-sheets-service-account.json
```

The following permissions were verified:

| Resource | Permissions |
|---|---|
| HavenBridge configuration directory | 700 |
| Credentials directory | 700 |
| Service account JSON file | 600 |

These permissions restrict ordinary local access to the owning user.

The credential file must never be committed to GitHub or included in screenshots, workflow documentation or troubleshooting output.

## 9. Linux Permission Verification

The following read-only commands can be used to verify credential protection:

```bash
ls -ld ~/.config/havenbridge

ls -ld ~/.config/havenbridge/credentials

stat -c '%a %U:%G %n' \
  ~/.config/havenbridge/credentials/google-sheets-service-account.json
```

Expected numeric permissions:

```text
700 - configuration directory
700 - credentials directory
600 - credential file
```

## 10. ELI10 — Linux Commands

| Command | Explanation |
|---|---|
| chmod 600 | Allows the file owner to read and write the file |
| chmod 700 | Gives the directory owner full directory access |
| ls -ld | Displays information about the directory itself |
| stat | Displays detailed file metadata |
| stat -c | Displays metadata using a custom format |
| %a | Numeric file permissions |
| %U | File owner's username |
| %G | File's group name |
| %n | File name |

## 11. ELI10 — Authentication Concepts

| Concept | Explanation |
|---|---|
| Authentication | Proving who you are |
| Authorization | Determining what you are allowed to access |
| OAuth 2.0 | A framework for granting delegated access |
| Access token | A temporary credential used to access a service |
| Refresh token | A credential used to obtain a new access token |
| Service account | An identity used by an application rather than a person |
| Private key | Sensitive cryptographic material used to prove identity |
| IAM | Identity and Access Management |
| Least privilege | Granting only the permissions required |
| Credential rotation | Replacing credentials periodically or after suspected exposure |

## 12. OAuth Versus Service Account

| Characteristic | OAuth User Authorization | Service Account |
|---|---|---|
| Identity | Human user | Application |
| Initial authorization | Interactive user consent | Machine credential configuration |
| Typical use | Delegated user access | Automated service access |
| Credential management | Access and refresh tokens | Machine credentials |
| HavenBridge purpose | Initial integration | Dedicated incident ingestion |

Service accounts still require secure credential management and lifecycle controls.

They do not eliminate authentication or security risks.

## 13. Security Risks and Limitations

The downloaded service account credential initially had permissions of 664 before being restricted to 600.

Restricting the permissions reduces future unauthorized local access but does not establish whether the credential was previously accessed.

Additional security considerations include:

- Service account key rotation.
- Secure credential backup.
- Reviewing unused OAuth credentials.
- Avoiding unnecessary long-lived credentials.
- Protecting the n8n encryption key.
- Reviewing workflow exports before publication.
- Confirming successful authenticated API execution.

Where practical, alternatives to long-lived service account keys should be evaluated.

## 14. Validation Status

The following configuration milestones were verified:

- Dedicated service account created.
- Spreadsheet Viewer access configured.
- General spreadsheet access restricted.
- Service account credential file secured.
- Credential directory permissions verified.

Successful end-to-end Google Sheets retrieval using the service account requires confirmed execution evidence before being declared complete.

## 15. Lessons Learned

A connected credential does not necessarily mean an authenticated workflow is operational.

Authentication and authorization must be tested independently.

Machine identities should be dedicated to specific workloads and granted only the permissions required.

Sensitive credential files must be stored outside source-control repositories.

Security configuration should be verified using observable evidence rather than assumptions.

## 16. Stage 4 Conclusion

A dedicated service account was introduced to support secure machine-to-machine Google Sheets access.

Credential storage and least-privilege access controls were established.

Final authenticated workflow execution and credential lifecycle validation remain outstanding.

No automated Kubernetes remediation was performed.

**Next:** Stage 5 — Ollama Integration.

---

## Supplementary Historical Evidence

Historical screenshot review confirmed successful service
account credential testing and retrieval of four spreadsheet
records using the dedicated service account.

The spreadsheet was shared with Viewer access and general
access remained Restricted.

The OAuth testing-mode refresh-token limitation was a likely
contributor to recurring authentication failures, but the
exact cause of every OAuth failure was not established.

The service account avoids dependence on interactive user
OAuth consent for this spreadsheet ingestion workflow.

Current credential validity must be verified before further
integration testing.

### Screenshot Evidence

![Google Sheets credential failure](assets/stage-04/google-sheets-credential-failure.png)

*Google Sheets credential failure.*

![OAuth connection failure](assets/stage-04/oauth-connection-failure.png)

*OAuth connection failure.*

![OAuth account reconnected](assets/stage-04/oauth-account-reconnected.png)

*OAuth account reconnected.*

![Google Sheets API enabled](assets/stage-04/google-sheets-api-enabled.png)

*Google Sheets API enabled.*

![OAuth testing mode](assets/stage-04/oauth-testing-mode.png)

*OAuth testing mode.*
