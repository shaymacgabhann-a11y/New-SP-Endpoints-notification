# ScalePad developer docs: changes detected 2026-12-10 06:46 UTC

Tracking 914 endpoints at https://developer.scalepad.com. **0 added · 0 removed · 7 changed**

## Changes across many endpoints (1)
- no longer deprecated - **7 endpoints** (Other)

## Endpoint-specific changes (7)
### Other
- [Clear Objective Responsibility](https://developer.scalepad.com/reference/clearclientobjectiveresponsibility)
  - route changed: `DELETE /controlmap/v1/clients/{client_id}/frameworks/{framework_id}/objectives/{objective_id}/raci/{person_id}` → `None None`
  - params removed: `path:client_id*`, `path:framework_id*`, `path:objective_id*`, `path:person_id*`
  - responses removed: `204`, `400`, `401`, `403`, `404`, `409` +1 more
- [Create Client's Objective Crosswalk](https://developer.scalepad.com/reference/03_createclientobjectivecrosswalk)
  - route changed: `POST /controlmap/v1/clients/{client_id}/frameworks/{framework_id}/objectives/{objective_id}/mappings` → `None None`
  - params removed: `path:client_id*`, `path:framework_id*`, `path:objective_id*`
  - request fields removed: `crosswalk`
  - responses removed: `204`, `400`, `401`, `404`, `500`
- [Create Evidence Request and Generate Signed URLs for Documents](https://developer.scalepad.com/reference/09_evidenceapi-1)
  - route changed: `POST /controlmap/v1/clients/{client_id}/evidences/{evidence_id}/documents/signed-url` → `None None`
  - params removed: `path:client_id*`, `path:evidence_id*`
  - request fields removed: `[].file_name`, `[].file_size_bytes`
  - responses removed: `201`, `400`, `401`, `404`, `500`
- [Delete Client's Objective Crosswalk](https://developer.scalepad.com/reference/04_deleteclientobjectivecrosswalk)
  - route changed: `POST /controlmap/v1/clients/{client_id}/frameworks/{framework_id}/objectives/{objective_id}/mappings/bulk-delete` → `None None`
  - params removed: `path:client_id*`, `path:framework_id*`, `path:objective_id*`
  - request fields removed: `crosswalk`
  - responses removed: `204`, `400`, `401`, `404`, `500`
- [Partially Update Client Objective](https://developer.scalepad.com/reference/06_updateclientobjectivebyid)
  - route changed: `PATCH /controlmap/v1/clients/{client_id}/objectives/{objective_id}` → `None None`
  - params removed: `path:client_id*`, `path:objective_id*`
  - request fields removed: `current_maturity`, `description`, `implementation_details`, `in_scope`, `remarks`, `status` +2 more
  - responses removed: `200`, `400`, `401`, `404`, `500`
- [Unmap Risk from Assets, Asset Types, Threats, Vulnerabilities, or Vendors](https://developer.scalepad.com/reference/bulkdeleteentitiesfromclientrisk)
  - route changed: `POST /controlmap/v1/clients/{client_id}/risks/{risk_id}/mappings/bulk-delete` → `None None`
  - params removed: `path:client_id*`, `path:risk_id*`
  - request fields removed: `action_item_codes`, `asset_codes`, `asset_type_names`, `control_codes`, `objective_codes`, `objective_ids` +3 more
  - responses removed: `204`, `400`, `401`, `404`, `500`
- [Update Client Procedure](https://developer.scalepad.com/reference/patchclientprocedure)
  - route changed: `PATCH /controlmap/v1/clients/{client_id}/procedures/{procedure_id}` → `None None`
  - params removed: `path:client_id*`, `path:procedure_id*`
  - request fields removed: `approver`, `code`, `contributors`, `data_classification`, `description`, `name` +6 more
  - responses removed: `200`, `400`, `401`, `403`, `404`, `409` +1 more
