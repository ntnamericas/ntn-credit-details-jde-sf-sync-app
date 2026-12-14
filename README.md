# ntn-credit-details-jde-sf-sync-app

A MuleSoft (Mule 4) application that copies rebate credit lines from JD Edwards (Oracle) into the Salesforce `Rebate_Credit_Summary__c` object.

It has no HTTP API. A scheduler runs it every 30 minutes.

## How it works

1. **Scheduler** starts `credit_details_main_flow` every 30 minutes.
2. **Job marker**: the current time in `America/New_York` is converted to a JDE Julian date and `HHmmss` time. The marker of the previous run is read from the object store (the current time is used if none is stored).
3. **Query JDE**: the SQL script for the environment is loaded and run against Oracle.
4. **Transform**: `creditDetailsData.dwl` maps JDE columns to Salesforce fields.
5. **Batch upsert**, for each line with a rebate number:
   - look up an existing `Rebate_Credit_Summary__c` by `Line__c`;
   - look up the related `Account` and `Rebate__c` IDs;
   - build a `POST` (new) or `PATCH` (existing) request;
   - send the requests to the Salesforce Composite API, aggregated in groups of 10.
6. **Save marker**: the current run's date and time are stored for the next run.

### JDE selection criteria

| Condition | Value |
|---|---|
| Company (`SDKCOO`) | `00010` |
| Line type (`SDLNTY`) | `RC`, `RP`, `RS` |
| Order type (`SDDCTO`) | `CR` |
| Reference (`SDVR01`) | contains `CP-MCA` or `CP-CPA` |
| Update date (`SDUPMJ`) | on or after the previous run's date |
| Time of day (`SDTDAY`) | earlier than the previous run's time |

Tables used: `F4211`, `F4101`, `F4780`, `F4106`, `F4104`, `F4102`.

| Environment | Schema |
|---|---|
| `dev` | `TESTDTA` |
| `uat` | `CRPDTA` |
| `prod` | `PRODDTA` |

### Key values

- `Line__c` (the match key): `<SDVR01>:(<SDDOCO>-<SDLNID / 1000>)`
- `Rebate_Number__c`: the 7 characters following `MCA` or `CPA` in `SDVR01`
- `Line__c`, `Name` and `Rebate_Number__c` are set only when a record is created, not when it is updated.

## Project structure

```
src/main/mule/
  credit_detail.xml                      Scheduler and main flow
  implementation/
    credit_detail_impl_flow.xml          JDE query and transformation
    credit_detail-sub-flow.xml           Salesforce batch upsert
  global_configuration.xml               Connectors, object stores, properties
  global_error_handler.xml               Error handling and email alerts
  credit_detail_impl_flow.xml            Older sub-flow, not referenced by the main flow
src/main/resources/
  dwl/                                   DataWeave transformations
  properties/                            Common and per-environment properties
  queryScript/                           JDE SQL, one file per environment
  log4j2.xml                             Logging
src/test/                                MUnit suites and sample data
```

## Requirements

- JDK 17
- Maven
- Mule Enterprise runtime (`pom.xml` targets 4.8.21; see [Known issues](#known-issues))
- Anypoint Studio (optional, for local development)
- Maven credentials for Anypoint Exchange and the MuleSoft repositories in `settings.xml`
- Network access to the JDE Oracle database, Salesforce and Microsoft 365

## Configuration

Two runtime arguments are required:

| Argument | Purpose |
|---|---|
| `mule.env` | Environment: `dev`, `uat` or `prod` |
| `encrypt.key` | Key that decrypts the secure properties (Blowfish) |

Properties are read from `src/main/resources/properties/`:

| File | Contents |
|---|---|
| `common.yaml` | Retry, reconnect and timeout settings |
| `<env>-properties.yaml` | Hosts, endpoints, object store and email settings |
| `<env>-secure-properties.yaml` | Encrypted credentials |

The connector configuration expects these groups of keys:

| Group | Keys |
|---|---|
| Database | `database.host`, `database.port`, `database.serviceName`, `database.userName`, `database.password` |
| Salesforce | `sf.tokenEndpoint`, `sf.oauth.consumerKey`, `sf.oauth.consumerSecret` |
| Outlook 365 | `outlook.BaseURL`, `outlook.tokenURL`, `outlook.scopes`, `outlook.user`, `outlook.client_id`, `outlook.client_secret` |
| SMTP | `smtp.host`, `smtp.port`, `smtp.user`, `smtp.password`, `smtp.to` |
| Object store | `objectstore.maxEntry`, `objectstore.ttl`, `objectstore.expInterval` |

Do not commit the encryption key or any plain-text credential.

## Build, test and run

Replace `<key>` with the encryption key.

Build:

```powershell
mvn clean package -DskipMunitTests "-Dmule.env=dev" "-Dencrypt.key=<key>"
```

Run the MUnit tests with a coverage report:

```powershell
mvn clean test "-Dmule.env=dev" "-Dencrypt.key=<key>"
```

To run locally, import the project into Anypoint Studio and add this to the VM arguments of the run configuration:

```
-M-Dmule.env=dev -M-Dencrypt.key=<key>
```

## Error handling and logging

- Connectivity and retry-exhausted errors are logged and emailed through Outlook 365 to the addresses in `smtp.to`.
- All other errors are logged only.
- Records that Salesforce rejects are logged and are not retried.
- Logs are written to `$MULE_HOME/logs/qwerty.log` (10 MB per file, 10 rollovers).

## Known issues

These come from reading the code; they have not been reproduced at runtime.

- **`dev` and `uat` configuration:** their property files define `salesforce.*` keys, but the connectors expect `sf.*`. Only `prod` has these, so `dev` and `uat` are likely to fail at startup.
- **Time filter:** the query selects rows whose `SDTDAY` is *earlier* than the previous run's time of day. This may skip recent changes.
- **Job marker timing:** the batch job runs asynchronously, so the marker can be saved before the upload finishes. Failed records are not picked up again automatically.
- **Runtime version:** `pom.xml` targets Mule 4.8.21, while `mule-artifact.json` sets `minMuleVersion` to 4.9.0.
