# Stage 3 — Google Sheets Integration

## 1. Objective

Integrate Google Sheets with self-hosted n8n to provide synthetic HavenBridge incident records for AI-assisted incident reporting.

This stage establishes the incident ingestion layer before introducing automated AI report generation and live monitoring alerts.

## 2. Architecture

```text
Google Sheets
      |
      v
n8n Workflow Trigger
      |
      v
Read Incident Records
      |
      v
Filter Incident Records
      |
      v
Duplicate Prevention
      |
      v
Incident Registry
```

Google Sheets provides synthetic incident data for controlled testing without affecting the live HavenBridge Kubernetes environment.

## 3. Incident Data Structure

The Google spreadsheet is named `HavenBridge Incident Demo`.

The worksheet is named `Sheet1`.

| Field | Purpose |
|---|---|
| Incident_ID | Unique incident identifier |
| Service | Affected application or infrastructure service |
| Severity | Reported incident severity |
| Alert | Short description of the detected issue |
| Observation | Available evidence describing the incident |
| Status | Reported incident lifecycle status |

## 4. Synthetic Incident Records

| Incident ID | Service | Severity | Scenario |
|---|---|---|---|
| HB-001 | havenbridge-api | Critical | API unavailable |
| HB-002 | havenbridge-postgres | Warning | PostgreSQL connectivity failure |
| HB-003 | havenbridge-api | Critical | API high error rate |
| HB-004 | havenbridge-api | Warning | API P95 latency above threshold |

These records are synthetic test fixtures and must not be interpreted as verified production incidents.

Incident identifiers may also be reused in isolated workflow tests with different scenarios. Each test must therefore preserve its original source data.

## 5. n8n Workflow Components

| Component | Responsibility |
|---|---|
| Manual Trigger | Start the workflow manually for testing |
| Schedule Trigger | Support periodic incident ingestion |
| Google Sheets | Retrieve incident records |
| Filter | Select records according to configured conditions |
| If | Evaluate duplicate-prevention conditions |
| Insert Row | Register eligible incident records |

The ingestion workflow is separate from the isolated Ollama AI report-generation test workflow.

## 6. Duplicate Prevention

The incident identifier is used to determine whether an incident has already been registered.

The intended behavior is to prevent repeated ingestion of the same incident.

```text
Read Incident
      |
      v
Check Incident ID
      |
      v
Already Registered?
      |
      +-- Yes --> Skip
      |
      +-- No ---> Register Incident
```

Existing incident records must not be deleted merely to repeat a test.

Duplicate-prevention behavior must be validated before connecting the workflow to live incident sources.

## 7. Authentication

The initial Google Sheets integration used OAuth 2.0.

Recurring credential reconnection problems led to the introduction of a dedicated Google service account.

The service account was granted Viewer access to the test spreadsheet to support least-privilege incident ingestion.

Authentication troubleshooting, credential protection and service account configuration are documented separately in Stage 4.

## 8. ELI10 — Key Concepts

| Concept | Simple explanation |
|---|---|
| Google Sheets | A digital notebook containing incident records |
| Trigger | An event that starts a workflow |
| Workflow | A sequence of connected tasks |
| Filter | A checkpoint that selects relevant records |
| Incident ID | A unique tracking number |
| Duplicate prevention | Avoiding repeated registration of the same incident |
| Incident registry | A record of incidents already received |
| Service account | A dedicated identity used by software |
| Least privilege | Giving software only the access it needs |

## 9. Implementation Status

The synthetic incident spreadsheet and ingestion workflow have been configured.

A dedicated service account has been created and granted Viewer access to the test spreadsheet.

The following items require further evidence or end-to-end validation:

- Successful Google Sheets retrieval using the service account.
- Scheduled ingestion execution.
- Duplicate-prevention behavior across repeated executions.
- Incident registry persistence.
- Integration between the ingestion workflow and the AI report-generation workflow.

## 10. Security and Safety

- Use synthetic incident records during development.
- Do not expose OAuth client secrets or service account private keys.
- Do not commit credential files to GitHub.
- Apply least-privilege access to external services.
- Preserve existing incident records during testing.
- Do not perform automated Kubernetes remediation.
- Require human review of AI-generated incident reports.

## 11. Project Scope

AI incident reporting is a parallel development and learning track within the HavenBridge project.

The core HavenBridge platform is not yet complete.

Outstanding core milestones include:

- Frontend development.
- Frontend integration with the FastAPI backend.
- End-to-end platform validation.
- Final platform documentation.

The future read-only Kubernetes Operations Agent will be developed after core platform completion.

## 12. Stage 3 Conclusion

Google Sheets provides a controlled source of synthetic incident information for the n8n incident ingestion workflow.

The integration configuration is documented, but final operational validation remains outstanding.

**Next:** Stage 4 — Authentication and Security.

---

## Supplementary Historical Evidence

Historical screenshot evidence confirms:

- Google Sheets retrieval returned four incident records.
- The filter retained three Open incidents.
- One Closed incident was discarded.
- The duplicate-prevention node returned no new records.
- The registry contained HB-001, HB-002 and HB-003.
- All three registry records had Pending report status.

These results supersede earlier statements that historical
Google Sheets retrieval and filtering remained unverified.

Current operational health, scheduled execution, new-record
insertion and end-to-end report generation require further
validation.

### Screenshot Evidence

![Initial incident ingestion workflow](assets/stage-03/initial-incident-ingestion-workflow.png)

*Initial incident ingestion workflow.*

![Successful Google Sheets retrieval](assets/stage-03/google-sheets-retrieval-success.png)

*Successful Google Sheets retrieval.*

![Incident ingestion execution](assets/stage-03/incident-ingestion-execution.png)

*Incident ingestion execution.*

![Open incident filtering](assets/stage-03/open-incident-filter-validation.png)

*Open incident filtering.*

![Duplicate prevention](assets/stage-03/duplicate-prevention-validation.png)

*Duplicate prevention.*

![Incident registry](assets/stage-03/incident-registry-pending-records.png)

*Incident registry.*
