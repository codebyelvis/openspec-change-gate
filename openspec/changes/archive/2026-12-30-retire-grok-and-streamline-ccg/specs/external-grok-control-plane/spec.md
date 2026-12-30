## ADDED Requirements

### Requirement: Historical Grok control-plane rebind records remain read-only validatable after target retirement

Retiring `grok-cli` from the active `required` portable sync target list SHALL NOT remove read-only validation support for historical archived schema-6 `grok-cli` control-plane rebind records, and SHALL keep Codex as the default owner when `references/external-control-plane-rebinds.json` is absent.

#### Scenario: Missing external pin keeps Codex owner after Grok retirement

- **WHEN** `grok-cli` is retired from active required sync targets and the external pin file is absent
- **THEN** any proposed schema-6 handoff setting `control_plane_owner.agent_product` to `grok-cli` SHALL still be rejected
- **AND** historical archived contracts previously bound under a valid single-entry pin remain read-only validatable
