# Incident Lifecycle

```mermaid
flowchart TD
    A["Incident Reported"] --> B["Log & Categorize"]
    B --> C["Assess Impact and Urgency"]
    C --> D["Investigate"]
    D --> E{"Cause identified?"}
    E -- "No" --> F["Collect More Evidence / Escalate"]
    F --> D
    E -- "Yes" --> G["Implement Recovery"]
    G --> H["Validate Service"]
    H --> I{"Service restored?"}
    I -- "No" --> D
    I -- "Yes" --> J["Document Resolution"]
    J --> K["Close / Follow Up"]
```

## Example Incident Record (Template)

| Field | Example / Guidance |
|---|---|
| Incident ID | Use a fictional or anonymized ID |
| Category | Server / Network / Application / Database / Endpoint |
| Impact | Describe affected service, not customer identities |
| Symptoms | Observable behavior and error messages with secrets removed |
| Investigation | Checks performed and evidence collected |
| Root cause | Confirmed cause, or state that it remains undetermined |
| Recovery | Actions taken to restore service |
| Validation | How service recovery was verified |
| Follow-up | Preventive action or documentation update |
