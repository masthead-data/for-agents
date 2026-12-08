# BigQuery Reservation Operations Reference

This reference provides the canonical SQL DDL and CLI commands for configuring BigQuery reservations, project options, and IAM permissions as dictated by Masthead compute-cost recommendations (`operations`).

> [!IMPORTANT]
> **Execution Hierarchy: SQL DDL First**:
> Always use native **BigQuery SQL DDL** (`CREATE RESERVATION`, `ALTER RESERVATION`, `ALTER PROJECT`) as the primary execution method.
> The `bq` CLI is used **only when BigQuery SQL DDL is not available**—specifically for setting reservation-scoped IAM policies in `ALLOW_FLEXIBLE_ASSIGNMENT` where no SQL DDL syntax exists.

---

## 1. `CREATE_RESERVATION`

Triggered when the recommendation establishes a new reservation for an unreserved or consolidated workload group.

- **Placeholders**: A reservation that does not exist yet is named with placeholders, `BQ_ADMIN_PROJECT:location.<EDITION>_RESERVATION_ID` after its edition: `STANDARD_RESERVATION_ID`, `ENTERPRISE_RESERVATION_ID` or `ENTERPRISE_PLUS_RESERVATION_ID`. Replace them with the customer's reservation admin project and designated reservation name consistently across all operations. A row that creates two reservations has both: give each its own name and use that name wherever its placeholder appears (`ENABLE_FLUID_AUTOSCALING`, `ALLOW_FLEXIBLE_ASSIGNMENT`, `RESERVATION_CONFIG`). The templates below write `RESERVATION_ID` for any of them.
- **Placeholder Scope**: A placeholder names a reservation within its own row only. Two rows that both create `ENTERPRISE_RESERVATION_ID` propose two separate reservations, each sized for its own workload. Putting both rows' workloads on one new reservation was not simulated: apply one row, then wait for the recommendations to refresh.
- **Baseline Slots**: Set `slot_capacity` from the operation. It is always `0`: the savings are simulated on autoscaling alone, with no baseline.
- **Max Autoscaling**: Set `autoscale_max_slots` to the exact value from the operation.
- **Edition**: Set `edition` (`STANDARD`, `ENTERPRISE`, or `ENTERPRISE_PLUS`) from the operation.
- **Idle Slots**: Set `ignore_idle_slots` to `true`. A `STANDARD` reservation can't share idle slots, and BigQuery rejects `false` for it. The savings are simulated on the reservation's own autoscaling. For `ENTERPRISE` and `ENTERPRISE_PLUS`, `false` is also valid: the reservation then uses idle baseline or committed slots of the same edition before it autoscales.

### 1. BigQuery SQL DDL

Documentation: [BigQuery SQL CREATE RESERVATION](https://cloud.google.com/bigquery/docs/reference/standard-sql/data-definition-language#create_reservation)

```sql
CREATE RESERVATION `BQ_ADMIN_PROJECT.region-LOCATION.RESERVATION_ID`
OPTIONS (
  edition = 'ENTERPRISE',      -- from "edition"
  slot_capacity = 0,           -- autoscale only (baseline = 0)
  autoscale_max_slots = 450,   -- from "autoscale_max_slots"
  ignore_idle_slots = true
);
```

### 2. Google Terraform Resource

Documentation: [`google_bigquery_reservation`](https://registry.terraform.io/providers/hashicorp/google/latest/docs/resources/bigquery_reservation)

```hcl
resource "google_bigquery_reservation" "reservation" {
  name              = "RESERVATION_ID"
  project           = "ADMIN_PROJECT"
  location          = "LOCATION"
  slot_capacity     = 0
  edition           = "ENTERPRISE"
  ignore_idle_slots = true

  autoscale {
    max_slots = 450
  }
}
```

### 3. `bq` CLI (`bq mk`)

*Use `bq` only when SQL DDL or Terraform execution is not available.*
Documentation: [`bq mk --reservation`](https://cloud.google.com/bigquery/docs/reference/bq-cli-reference#bq_mk)

```bash
bq mk \
  --project_id=ADMIN_PROJECT \
  --location=LOCATION \
  --reservation \
  --slots=0 \
  --edition=ENTERPRISE \
  --autoscale_max_slots=450 \
  --ignore_idle_slots=true \
  RESERVATION_ID
```

---

## 2. `ALTER_RESERVATION`

Triggered when resizing or modifying an existing reservation, and also when the reservation keeps its size but has a baseline (`prev_slot_capacity` above `0`): the savings are simulated with no baseline, so the operation moves the baseline to autoscaling.

- **Target**: Use the exact existing reservation resource path from `reservation` (`<project>:<location>.<id>`).
- **Options**: Set `autoscale_max_slots` and `slot_capacity` from the operation, and `edition` if it differs from the reservation's current one. `slot_capacity` is always `0`: the savings are simulated on autoscaling alone, so a baseline left on the reservation is billed on top of them. Check the reservation's current baseline first, and stop if a capacity commitment covers it.
- **Rollback Tracking**: Note `prev_max_reservation_size` and `prev_slot_capacity` in your proposal summary so the operator can roll back if needed.

### 1. BigQuery SQL DDL

Documentation: [BigQuery SQL ALTER RESERVATION](https://cloud.google.com/bigquery/docs/reference/standard-sql/data-definition-language#alter_reservation)

```sql
ALTER RESERVATION `ADMIN_PROJECT.region-LOCATION.RESERVATION_ID`
SET OPTIONS (
  slot_capacity = 0,           -- from "slot_capacity"
  autoscale_max_slots = 400    -- from "autoscale_max_slots"
);
```

### 2. Google Terraform Resource

Documentation: [`google_bigquery_reservation`](https://registry.terraform.io/providers/hashicorp/google/latest/docs/resources/bigquery_reservation)

```hcl
resource "google_bigquery_reservation" "reservation" {
  # Modify slot_capacity and autoscale.max_slots on the existing reservation resource
  slot_capacity = 0

  autoscale {
    max_slots = 400
  }
}
```

### 3. `bq` CLI (`bq update`)

*Use `bq` only when SQL DDL or Terraform execution is not available.*
Documentation: [`bq update --reservation`](https://cloud.google.com/bigquery/docs/reference/bq-cli-reference#bq_update)

```bash
bq update \
  --project_id=ADMIN_PROJECT \
  --location=LOCATION \
  --reservation \
  --slots=0 \
  --autoscale_max_slots=400 \
  RESERVATION_ID
```

---

## 3. `ENABLE_FLUID_AUTOSCALING`

Configures the BigQuery admin project to allow fluid autoscaling across reservations in the region.

The operation is listed for every recommendation with a simulated reservation, also when the reservation keeps its size and no `CREATE_RESERVATION` or `ALTER_RESERVATION` comes before it: the savings assume fluid autoscaling. If the reservation is already in the list, this step has nothing to change.

Each operation names one reservation by `project`, `location` and `reservation_id`. When a row has two reservations in the same admin project and location, add both IDs to the list in one statement: the option replaces the whole list, so a second statement written from the same starting list would drop the first reservation.

> [!WARNING]
> **Append Only**: Always inspect the existing project configuration first. Append the new reservation ID to the existing list—**never overwrite** the array, or other reservations in the project will lose fluid autoscaling.

### 1. BigQuery SQL DDL

Documentation: [BigQuery SQL ALTER PROJECT](https://cloud.google.com/bigquery/docs/reference/standard-sql/data-definition-language#alter_project)

```sql
-- Step 1: Inspect existing project options
SELECT option_value
FROM `ADMIN_PROJECT.region-LOCATION.INFORMATION_SCHEMA.PROJECT_OPTIONS`
WHERE option_name = 'preflight_fluid_autoscaling_reservations';

-- Step 2: Append the reservation ID to the array
ALTER PROJECT `ADMIN_PROJECT`
SET OPTIONS (
  `region-LOCATION.preflight_fluid_autoscaling_reservations` = [
    -- Retain all existing reservations here
    'existing-reservation-1',
    'RESERVATION_ID'
  ]
);
```

### 2. Terraform Pattern

Documentation: [`terraform_data`](https://developer.hashicorp.com/terraform/language/resources/terraform-data) / [`google_bigquery_reservation`](https://registry.terraform.io/providers/hashicorp/google/latest/docs/resources/bigquery_reservation)

Because project-level BigQuery options are governed via SQL DDL, maintain them in Terraform using a `terraform_data` provisioner that tracks reservation definitions:

```hcl
resource "terraform_data" "fluid_autoscaling_config" {
  triggers_replace = [
    sha256(join(",", sort([google_bigquery_reservation.reservation.name, "existing-reservation-1"])))
  ]

  provisioner "local-exec" {
    interpreter = ["/bin/bash", "-c"]
    command     = <<-EOT
      set -euo pipefail
      bq query \
        --project_id="ADMIN_PROJECT" \
        --location="LOCATION" \
        --nouse_legacy_sql \
        "ALTER PROJECT \`ADMIN_PROJECT\` SET OPTIONS (\`region-LOCATION.preflight_fluid_autoscaling_reservations\` = ['existing-reservation-1', '${google_bigquery_reservation.reservation.name}']);"
    EOT
  }

  depends_on = [
    google_bigquery_reservation.reservation
  ]
}
```

### 3. `bq` CLI (`bq query`)

*Use `bq` only when running SQL DDL directly via CLI.*
Documentation: [`bq query`](https://cloud.google.com/bigquery/docs/reference/bq-cli-reference#bq_query)

```bash
bq query \
  --project_id=ADMIN_PROJECT \
  --location=LOCATION \
  --nouse_legacy_sql \
  "ALTER PROJECT \`ADMIN_PROJECT\` SET OPTIONS (\`region-LOCATION.preflight_fluid_autoscaling_reservations\` = ['existing-reservation-1', 'RESERVATION_ID']);"
```

---

## 4. `ALLOW_FLEXIBLE_ASSIGNMENT`

Grants listed service accounts or user identities permission to route jobs directly to the specific reservation (`bigquery.reservations.use`).

> [!IMPORTANT]
> **No Reservation SQL DDL or Dedicated Terraform IAM Resource**: BigQuery standard SQL does not support `GRANT` or `REVOKE` statements on reservation resources, and the Google Terraform provider does not include a dedicated `bigquery_reservation_iam` resource. To avoid granting project-wide reservation access, apply IAM bindings directly to the **reservation resource itself** using the `bq` CLI (`--reservation`) or declare a scoped [`google_project_iam_member`](https://registry.terraform.io/providers/hashicorp/google/latest/docs/resources/google_project_iam#google_project_iam_member) with an IAM condition in Terraform.

- **Target Resource**: `ADMIN_PROJECT:LOCATION.RESERVATION_ID`
- **Role**: `roles/bigquery.resourceEditor` (supported least-privilege predefined role on reservations providing `bigquery.reservations.use`)
- **Terraform Resource**: [`google_project_iam_member`](https://registry.terraform.io/providers/hashicorp/google/latest/docs/resources/google_project_iam#google_project_iam_member) (with IAM condition scoping `resource.name` to the reservation)
- **CLI Commands**: [`bq get-iam-policy`](https://cloud.google.com/bigquery/docs/reference/bq-cli-reference#bq_get-iam-policy) and [`bq set-iam-policy`](https://cloud.google.com/bigquery/docs/reference/bq-cli-reference#bq_set-iam-policy) with `--reservation`.

### 1. Google Terraform Resource

Documentation: [`google_project_iam_member`](https://registry.terraform.io/providers/hashicorp/google/latest/docs/resources/google_project_iam#google_project_iam_member)

Because the Google provider does not provide a dedicated reservation IAM resource, declare scoped access at the project level using an IAM condition:

```hcl
resource "google_project_iam_member" "flexible_assignment" {
  project = "ADMIN_PROJECT"
  role    = "roles/bigquery.resourceEditor"
  member  = "serviceAccount:runner-sa@PROJECT.iam.gserviceaccount.com"

  condition {
    title       = "reservation_scoped_access"
    description = "Scope resourceEditor to target reservation"
    expression  = "resource.name == 'projects/ADMIN_PROJECT/locations/LOCATION/reservations/RESERVATION_ID'"
  }
}
```

### 2. `bq` CLI (`bq get-iam-policy` / `bq set-iam-policy`)

*Used when Terraform is not managing IAM bindings.*

#### Step 1: Export Current Policy

Documentation: [`bq get-iam-policy`](https://cloud.google.com/bigquery/docs/reference/bq-cli-reference#bq_get-iam-policy)

```bash
bq get-iam-policy \
  --project_id=ADMIN_PROJECT \
  --location=LOCATION \
  --reservation \
  ADMIN_PROJECT:LOCATION.RESERVATION_ID > /tmp/policy.json
```

#### Step 2: Add Principal Binding

Update `/tmp/policy.json` to grant `roles/bigquery.resourceEditor` to the listed principals using `jq`:

```bash
jq '
  .bindings = (
    if (.bindings | any(.role == "roles/bigquery.resourceEditor")) then
      .bindings | map(
        if .role == "roles/bigquery.resourceEditor" then
          .members = ((.members + ["serviceAccount:runner-sa@PROJECT.iam.gserviceaccount.com"]) | unique)
        else . end
      )
    else
      .bindings + [{
        "role": "roles/bigquery.resourceEditor",
        "members": ["serviceAccount:runner-sa@PROJECT.iam.gserviceaccount.com"]
      }]
    end
  )
' /tmp/policy.json > /tmp/updated_policy.json
```

#### Step 3: Apply Updated Policy to Reservation

Documentation: [`bq set-iam-policy`](https://cloud.google.com/bigquery/docs/reference/bq-cli-reference#bq_set-iam-policy)

```bash
bq set-iam-policy \
  --project_id=ADMIN_PROJECT \
  --location=LOCATION \
  --reservation \
  ADMIN_PROJECT:LOCATION.RESERVATION_ID \
  /tmp/updated_policy.json
```
