# Stage 8 — Workflow Backup and Sanitization

## 1. Objective

Establish a protected and verifiable backup of the HavenBridge AI incident reporting workflow before introducing further development changes.

This stage demonstrates:

- Workflow configuration backup.
- Linux file permission management.
- SHA-256 integrity verification.
- Credential protection.
- Workflow sanitization.
- Structural validation.
- Secure preparation for version control.
- Configuration recovery planning.

The preserved baseline provides a recovery reference before introducing dynamic namespace support, prompt and validator improvements, and bounded AI self-correction.

## 2. Verified Workflow Baseline

| Component | Configuration |
|---|---|
| Workflow name | HavenBridge — Ollama AI Test |
| Baseline version | 2.0 |
| Validator version | 2.0 |
| Export date | November 28, 2026 |
| Sanitization date | November 29, 2026 |
| Integrity revalidation date | December 2, 2026 |
| Workflow nodes | 7 |
| Export format | JSON |
| Host | syrus |

The baseline represents the isolated AI report generation and validation workflow.

It does not represent the completed HavenBridge AI incident reporting solution or the future Kubernetes Operations Agent.

## 3. Backup and Sanitization Architecture

```text
n8n Workflow v2.0
        |
        v
Export Original JSON
        |
        v
Protect File Permissions
        |
        v
Generate SHA-256 Checksum
        |
        +------------------------+
        |                        |
        v                        v
Private Recovery Baseline    Sanitized Copy
                                 |
                                 v
                         Structural Validation
                                 |
                                 v
                         Manual Security Review
                                 |
                                 v
                         Restoration Testing
                                 |
                                 v
                         Approved Git Version Control
```

The original export remains private and unchanged.

Only an appropriately reviewed sanitized copy may be considered for inclusion in Git.

## 4. Workflow Export

The workflow was exported from the n8n user interface as a JSON file.

The original export was saved outside the Git repository.

```text
~/Documents/SBCCI/
```

The backup files are:

```text
havenbridge-ollama-ai-test-v2.0-baseline-20261128.json
havenbridge-ollama-ai-test-v2.0-baseline-20261128.json.sha256
havenbridge-ollama-ai-test-v2.0-sanitized.json
```

Keeping the original export outside the repository reduces the risk of accidentally committing environment-specific information.

The workflow export is not a complete backup of the n8n installation.

## 5. Workflow Components

The preserved workflow contains seven nodes:

1. When clicking ‘Execute workflow’
2. Prepare Incident Data
3. Message a model
4. Validate AI Report
5. Validation Passed?
6. Prepare for Human Review
7. Flag Report for Correction

The successful and failed validation branches both preserve the requirement for human review.

No Kubernetes commands are executed by this workflow.

## 6. File Permission Protection

The original export, checksum and sanitized copy are protected using Linux file permissions of 600.

Example protection command:

```bash
chmod 600 "$ORIGINAL" "$SANITIZED" "$CHECKSUM"
```

This command changes file permissions and should only be executed against the intended files.

Permission 600 means:

| Identity | Permission |
|---|---|
| Owner | Read and write |
| Group | No access |
| Others | No access |

The verified files are owned by alabi:alabi.

File permissions reduce unauthorized local access but do not replace encryption, secure backups or appropriate administrative access controls.

## 7. File Metadata Verification

The following read-only command was used to inspect file metadata:

```bash
stat -c '%a %U:%G %s %y %n' \
  "$ORIGINAL" \
  "$SANITIZED" \
  "$CHECKSUM"
```

Verified results:

| File | Permissions | Size |
|---|---|---|
| Original workflow | 600 | 14,915 bytes |
| Sanitized workflow | 600 | 14,694 bytes |
| SHA-256 checksum file | 600 | 121 bytes |

The sanitized workflow is 221 bytes smaller than the original export.

File size differences alone do not establish that sanitization was performed correctly.

## 8. SHA-256 Integrity Verification

SHA-256 generates a cryptographic fingerprint of a file.

The original workflow fingerprint was saved in a separate checksum file.

The verified original SHA-256 value is:

```text
5f8223652ed7f0d593ea17e35fc681d5a14ef8a3faff7b7ec13149540ad627a2
```

The original backup was verified using:

```bash
cd "$HOME/Documents/SBCCI"

sha256sum -c \
  havenbridge-ollama-ai-test-v2.0-baseline-20261128.json.sha256
```

Observed result:

```text
havenbridge-ollama-ai-test-v2.0-baseline-20261128.json: OK
```

This confirms that the current original workflow matches its saved checksum.

It does not independently establish the authenticity of the checksum file or prove that the workflow is operational.

## 9. Sanitized Workflow Fingerprint

The sanitized workflow has the following verified SHA-256 fingerprint:

```text
f795b76180031d399d359ffb182126ac5573c0f7637e30b0547429dbd6aa2ba7
```

The original and sanitized fingerprints differ because specific fields were deliberately removed.

The sanitized fingerprint was calculated during evidence collection.

A separate trusted checksum file for the sanitized workflow has not yet been established.

## 10. Sensitive Field Inspection

The original workflow was inspected for potentially sensitive configuration fields.

Two environment-specific fields were identified:

```text
workflow.nodes[1].credentials
workflow.meta.instanceId
```

The credentials field contained an n8n credential reference.

A credential reference is not necessarily the underlying credential secret.

Nevertheless, it was removed to reduce environment-specific information and improve workflow portability.

The instance identifier was also removed.

No pinned execution data was identified.

## 11. Automated Secret Screening

An earlier automated inspection checked the workflow export for the following categories:

- Private key markers.
- Bearer tokens.
- GitHub tokens.
- OpenAI-style API keys.
- Google API keys.
- Email addresses.
- HTTP and HTTPS URLs.
- Private IPv4 addresses.

No matches were reported by the configured screening patterns.

These results are limited to the patterns used during the inspection.

Automated screening does not prove that a file is free of sensitive information.

Manual security review remains mandatory before publication.

## 12. Workflow Sanitization

A separate sanitized JSON file was created.

The original export was not overwritten.

The sanitization process removed:

| Field | Result |
|---|---|
| Node credential reference | One removed |
| Instance identifier | Removed |
| Workflow nodes | Preserved |
| Node parameters | Preserved |
| Workflow connections | Preserved |

The sanitized workflow remains protected with permissions of 600.

The original workflow checksum was revalidated after sanitization.

## 13. Structural Validation

Python was used to compare the original and sanitized workflow structures.

The comparison evaluated eight conditions.

| Validation check | Observed result |
|---|---|
| Workflow name preserved | PASS |
| Node count preserved | PASS |
| Workflow connections preserved | PASS |
| Node parameters preserved | PASS |
| Credential references removed | PASS |
| Instance ID removed | PASS |
| No pinned data | PASS |
| Only approved fields removed | PASS |

All eight checks passed.

Observed summary:

```text
Workflow: HavenBridge — Ollama AI Test
Total nodes: 7
Credential references removed: 1
Instance ID removed: True

Checks passed: 8/8
SANITIZED WORKFLOW VALIDATION PASSED
```

## 14. Structural Comparison Method

The validation process loaded both JSON files into Python memory.

The original data structure was then modified in memory to remove the same approved fields removed during sanitization.

The resulting data structure was compared with the sanitized workflow.

Example:

```python
for node in original["nodes"]:
    if "credentials" in node:
        node.pop("credentials")

if "instanceId" in original.get("meta", {}):
    original["meta"].pop("instanceId")

only_approved_fields_removed = original == sanitized
```

The comparison confirmed that the sanitized workflow matched the expected structure after removal of the approved fields.

The in-memory modifications did not modify the original JSON file on disk.

## 15. Read-Only Integrity Revalidation

The following commands can be used to repeat the file metadata and integrity checks:

```bash
(
  set -e

  BASE="$HOME/Documents/SBCCI"

  ORIGINAL="$BASE/havenbridge-ollama-ai-test-v2.0-baseline-20261128.json"

  SANITIZED="$BASE/havenbridge-ollama-ai-test-v2.0-sanitized.json"

  CHECKSUM="${ORIGINAL}.sha256"

  stat -c '%a %U:%G %s %y %n' \
    "$ORIGINAL" \
    "$SANITIZED" \
    "$CHECKSUM"

  cd "$BASE"

  sha256sum -c "$CHECKSUM"

  sha256sum "$ORIGINAL" "$SANITIZED"
)
```

These commands inspect the files without modifying them.

The original workflow integrity check must succeed before the export is used as a recovery reference.

## 16. ELI10 — Linux Commands

| Command | Explanation |
|---|---|
| stat | Displays detailed information about a file |
| stat -c | Displays selected metadata using a custom format |
| %a | Displays numeric file permissions |
| %U | Displays the file owner's username |
| %G | Displays the file's group |
| %s | Displays file size in bytes |
| %y | Displays the last modification timestamp |
| %n | Displays the filename |
| chmod | Changes file permissions |
| sha256sum | Calculates a SHA-256 fingerprint |
| sha256sum -c | Compares a file against a saved checksum |
| umask 077 | Restricts default permissions for newly created files |
| set -e | Stops the shell sequence when an unhandled command fails |

## 17. ELI10 — Python Concepts

| Concept | Explanation |
|---|---|
| json.loads() | Converts JSON text into Python data |
| Path() | Represents a filesystem path |
| read_text() | Reads a file as text |
| Dictionary | Stores information as key-value pairs |
| pop() | Removes an entry from a data structure |
| len() | Counts items |
| all() | Checks whether every supplied condition is true |
| sum() | Adds values together |
| == | Compares two values for equality |
| raise SystemExit | Stops the program with a specified result |

## 18. Backup Versus Sanitization

Backup and sanitization serve different purposes.

| Original backup | Sanitized workflow |
|---|---|
| Private recovery reference | Candidate for sharing and version control |
| Preserves original exported configuration | Removes selected environment-specific fields |
| Protected outside Git | Requires security review before Git inclusion |
| Verified against saved checksum | Verified through structural comparison |
| Must remain unchanged | May require additional sanitization |

Neither file should be treated as a complete n8n disaster recovery backup.

## 19. Workflow Restoration Planning

A future controlled restoration test should:

1. Verify the original backup checksum.
2. Inspect the sanitized workflow for sensitive information.
3. Import the sanitized workflow as a separate test workflow.
4. Confirm that all seven nodes are present.
5. Verify the node connections.
6. Reassign the required Ollama credential.
7. Confirm that the workflow remains inactive until reviewed.
8. Execute a controlled synthetic incident test.
9. Verify successful and failed validation branches.
10. Confirm that automatic delivery remains unapproved.
11. Document the restoration results.

The existing baseline workflow must not be overwritten during restoration testing.

Restoration testing has not yet been completed.

## 20. Relationship to Full n8n Recovery

The workflow export preserves the exported workflow configuration.

It does not independently preserve:

- All n8n workflows.
- The complete n8n database.
- Encrypted credential records.
- The n8n encryption key.
- Execution history.
- Docker Compose configuration.
- Persistent volume contents.
- Ollama model files.
- Host systemd service configuration.

A complete disaster recovery procedure must address these components separately.

The n8n encryption key and credential material must be protected and must never be committed to Git.

## 21. Git Repository Preparation

The intended documentation location is:

```text
docs/ai-incident-reporting/phase-2-n8n/
```

The proposed location for an approved sanitized workflow is:

```text
docs/ai-incident-reporting/phase-2-n8n/workflows/
```

The documentation branch is:

```text
docs/phase-2-n8n
```

The original workflow export, credential files and other sensitive recovery material must remain outside Git.

The sanitized workflow must not be committed until the required security review and restoration validation have been completed.

Documentation may be reviewed and committed independently of the workflow export.

## 22. Security Controls

The following controls have been implemented or verified:

- Private storage of the original workflow export.
- Restrictive file permissions.
- SHA-256 verification of the original backup.
- Creation of a separate sanitized copy.
- Removal of environment-specific credential references.
- Removal of the instance identifier.
- Automated pattern-based secret screening.
- Structural comparison of original and sanitized workflows.
- Preservation of the original workflow configuration.

Additional controls remain outstanding:

- Final manual security inspection.
- Independent backup storage.
- Controlled workflow restoration testing.
- Sanitized workflow approval for version control.
- Periodic recovery testing.

A checksum verifies file integrity relative to a trusted reference.

It does not provide confidentiality or independently establish authenticity.

## 23. Relationship to Future AI Development

The preserved workflow provides a stable reference before introducing version 2.1 development changes.

Proposed improvements include:

1. Dynamic namespace support.
2. Incident input schema validation.
3. Prompt and validator alignment.
4. Structured troubleshooting recommendations.
5. Expanded regression testing.
6. Bounded AI self-correction.
7. Human approval and controlled report delivery.
8. Live Prometheus and Alertmanager integration.

Development changes should be introduced in a separate workflow.

The version 2.0 baseline must remain available for comparison and recovery.

## 24. Relationship to the Long-Term Agentic AI Roadmap

The current incident reporting workflow provides foundational experience in:

- Structured incident data.
- Local AI inference.
- Prompt engineering.
- Deterministic validation.
- Human oversight.
- Configuration management.
- Secure workflow recovery.

These capabilities support the future HavenBridge Kubernetes Operations Agent.

The future agent will be designed to inspect approved Kubernetes resources, logs, Events, Prometheus metrics and project runbooks.

It will operate using independently enforced read-only access controls.

The full agentic AI phase remains separate from the current incident reporting implementation and will begin after completion of the core HavenBridge platform.

Frontend development, frontend and backend integration, and final platform validation remain outstanding.

## 25. Lessons Learned

A workflow export should be protected immediately after creation.

File integrity should be verified before and after sanitization.

Original backups should never be overwritten during sanitization.

Automated secret screening is useful but insufficient on its own.

Structural equivalence does not prove operational equivalence.

A backup is not fully recovery-tested until restoration has been demonstrated.

Stable baselines make controlled development and rollback easier.

## 26. Stage 8 Conclusion

The original HavenBridge AI incident reporting workflow v2.0 has been exported, protected and verified against its saved SHA-256 checksum.

A separate sanitized workflow has been created.

All eight structural validation checks passed during the December 2, 2026 evidence collection.

The seven workflow nodes, node parameters and workflow connections were preserved.

One credential reference and the instance identifier were removed.

Manual security review and controlled restoration testing remain outstanding.

The original workflow remains private and unchanged.

**Next:** Update the Phase 2 README, review the complete documentation set and prepare the documentation pull request.

---

## Supplementary Historical Evidence

The original workflow export was preserved and its
SHA-256 checksum verified.

The sanitized export passed all eight structural checks.

Structural validation does not guarantee that an export
is free of sensitive information or can be restored
successfully at runtime.

Raw workflow exports and credential files remain outside
this documentation commit.

### Screenshot Evidence

![n8n workflow export menu](assets/stage-08/n8n-workflow-export-menu.png)

*n8n workflow export menu.*
