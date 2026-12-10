# ScalePad developer docs: changes detected 2026-12-10 08:10 UTC

Tracking 914 endpoints at https://developer.scalepad.com. **0 added · 0 removed · 7 changed**

## Changes across many endpoints (1)
- no longer deprecated - **7 endpoints** (ControlMap API)

## Endpoint-specific changes (7)
### ControlMap API
- [POST /controlmap/v1/clients/{client_id}/evidences/{evidence_id}/documents/signed-url - Create Evidence Request and Generate Signed URLs for Documents](https://developer.scalepad.com/reference/09_evidenceapi-1)
  - route changed: `None None` → `POST /controlmap/v1/clients/{client_id}/evidences/{evidence_id}/documents/signed-url`
  - params added: `path:client_id*`, `path:evidence_id*`
  - request fields added: `[].file_name`, `[].file_size_bytes`
  - responses added: `201`, `400`, `401`, `404`, `500`
- [POST /controlmap/v1/clients/{client_id}/frameworks/{framework_id}/objectives/{objective_id}/mappings - Create Client's Objective Crosswalk](https://developer.scalepad.com/reference/03_createclientobjectivecrosswalk)
  - route changed: `None None` → `POST /controlmap/v1/clients/{client_id}/frameworks/{framework_id}/objectives/{objective_id}/mappings`
  - params added: `path:client_id*`, `path:framework_id*`, `path:objective_id*`
  - request fields added: `crosswalk`
  - responses added: `204`, `400`, `401`, `404`, `500`
- [POST /controlmap/v1/clients/{client_id}/frameworks/{framework_id}/objectives/{objective_id}/mappings/bulk-delete - Delete Client's Objective Crosswalk](https://developer.scalepad.com/reference/04_deleteclientobjectivecrosswalk)
  - route changed: `None None` → `POST /controlmap/v1/clients/{client_id}/frameworks/{framework_id}/objectives/{objective_id}/mappings/bulk-delete`
  - params added: `path:client_id*`, `path:framework_id*`, `path:objective_id*`
  - request fields added: `crosswalk`
  - responses added: `204`, `400`, `401`, `404`, `500`
- [DELETE /controlmap/v1/clients/{client_id}/frameworks/{framework_id}/objectives/{objective_id}/raci/{person_id} - Clear Objective Responsibility](https://developer.scalepad.com/reference/clearclientobjectiveresponsibility)
  - route changed: `None None` → `DELETE /controlmap/v1/clients/{client_id}/frameworks/{framework_id}/objectives/{objective_id}/raci/{person_id}`
  - params added: `path:client_id*`, `path:framework_id*`, `path:objective_id*`, `path:person_id*`
  - responses added: `204`, `400`, `401`, `403`, `404`, `409` +1 more
- [PATCH /controlmap/v1/clients/{client_id}/objectives/{objective_id} - Partially Update Client Objective](https://developer.scalepad.com/reference/06_updateclientobjectivebyid)
  - route changed: `None None` → `PATCH /controlmap/v1/clients/{client_id}/objectives/{objective_id}`
  - params added: `path:client_id*`, `path:objective_id*`
  - request fields added: `current_maturity`, `description`, `implementation_details`, `in_scope`, `remarks`, `status` +2 more
  - responses added: `200`, `400`, `401`, `404`, `500`
- [PATCH /controlmap/v1/clients/{client_id}/procedures/{procedure_id} - Update Client Procedure](https://developer.scalepad.com/reference/patchclientprocedure)
  - route changed: `None None` → `PATCH /controlmap/v1/clients/{client_id}/procedures/{procedure_id}`
  - params added: `path:client_id*`, `path:procedure_id*`
  - request fields added: `approver`, `code`, `contributors`, `data_classification`, `description`, `name` +6 more
  - responses added: `200`, `400`, `401`, `403`, `404`, `409` +1 more
- [POST /controlmap/v1/clients/{client_id}/risks/{risk_id}/mappings/bulk-delete - Unmap Risk from Assets, Asset Types, Threats, Vulnerabilities, or Vendors](https://developer.scalepad.com/reference/bulkdeleteentitiesfromclientrisk)
  - route changed: `None None` → `POST /controlmap/v1/clients/{client_id}/risks/{risk_id}/mappings/bulk-delete`
  - params added: `path:client_id*`, `path:risk_id*`
  - request fields added: `action_item_codes`, `asset_codes`, `asset_type_names`, `control_codes`, `objective_codes`, `objective_ids` +3 more
  - responses added: `204`, `400`, `401`, `404`, `500`
