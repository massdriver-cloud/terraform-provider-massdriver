# Changelog

## Unreleased

### Fixed

- **`massdriver_imported_resource`** no longer replaces the resource on every
  plan when `resource_type` has no version, such as `aws-vpc`. The API creates
  the resource with the latest published version of the type and returns it as
  `aws-vpc@1.2.3`. The resource keeps that version, so a later release of the
  type does not plan a replacement. A pinned version, such as `aws-vpc@1.0.0`,
  still has to match.

### Removed

- The `component` argument of the **`massdriver_stash_entry`** resource and
  the **`massdriver_stash_entry`** and **`massdriver_stash_entries`** data
  sources. Massdriver no longer has a component stash. Use `project`,
  `environment`, `instance`, or `deployment`. An import ID that starts with
  `component:` is rejected.

## 2.8.0

### Added

- **`massdriver_stash_entry`** (alpha) writes one entry to the stash of a
  project, environment, component, instance, or deployment. It works with an
  API key or with the deployment token inside a bundle deployment.
  - Set exactly one of `value` or `sensitive_value`. `sensitive_value` writes
    a sensitive entry and is hidden in plan output. When the caller cannot
    read a sensitive value back, state keeps the configured value.
  - With `format = "JSON"`, values that differ only in key order or
    whitespace do not show as changes.
  - Changing the scope or `key` replaces the entry. Changing an entry with
    `immutable = true` deletes it and writes it again.
  - An entry that expires (`ttl`) or is deleted outside Terraform is written
    again on the next apply.
  - Import by `<kind>:<scope-id>/<key>`.
- **`massdriver_stash_entry`** and **`massdriver_stash_entries`** data sources
  (alpha) read one entry, or list a stash's entries with an optional
  `key_prefix`.

### Changed

- massdriver-sdk-go is v0.6.0.

## 2.7.0

### Added

- **`massdriver_event_destination`** exports `signing_secret`, the Standard
  Webhooks secret that signs each request, so a configuration can give it to
  the service that receives the events. It is sensitive, and empty for
  adapters that do not sign.

## 2.6.0

### Added

- **`massdriver_event_destination`** sends the organization's audit log
  events to a place outside Massdriver, such as an HTTP endpoint. It selects
  events with `event_types`, `attributes`, and a jq `condition`. `adapter`
  forces replacement.
  - `auth` is a write-only argument (Terraform 1.11 or OpenTofu 1.11 or
    later). It is sent on create and when `auth_version` changes, because the
    API never returns it.
  - `paused` pauses and resumes the destination. When Massdriver pauses a
    failing destination, the next plan shows `paused` changing back to
    `false`, and apply resumes it.
- **`massdriver_event_types`** data source lists the event catalog, so
  `event_types` can be checked against it.

## 2.5.0

### Added

- **`massdriver_custom_attribute`** declares an organization custom attribute:
  its `key`, `scope` (`PROJECT`, `ENVIRONMENT`, `COMPONENT`, or `REPO`), the
  closed set of `values` it may take, and whether it's `required`. `key` and
  `scope` force replacement. `required` defaults to `false`, unlike the
  platform's own default of `true`, so declaring an attribute doesn't
  silently make it mandatory org-wide. Import by key or ID.
- **`massdriver_organization_settings`** manages the configured
  organization's settings:
  - `grant_new_bundles_to_all_projects` grants each new bundle repository to
    every project.
  - `naming_convention` sets the Liquid template that names provisioned
    cloud resources; `""` restores the default.
  - `default_tags` picks the custom attribute keys sent to deployments as
    default tags; `[]` sends only `managed-by` and `md-instance`.

  Only the arguments you set are managed, and destroying the resource leaves
  the settings as they are.

### Changed

- Importers of API-key resources now report a missing API key instead of
  running without one.

## 2.4.0

### Added

- **`massdriver_service_account`** creates a service account and exposes the
  access token the platform issues with it as the sensitive `token`
  attribute. The token is returned only once, at creation: there's no way to
  re-fetch it or mint another from an admin key, so rotating it means
  replacing the resource (`terraform apply -replace`, or
  `replace_triggered_by` on a `time_rotating`). `token_expiration_minutes`
  is required and forces replacement. Imported service accounts have an
  empty `token`.
- **`massdriver_service_account_group_membership`** adds a service account to
  a group. A new service account has no permissions until it belongs to one.
  Import with `<group_id>/<service_account_id>`.

## 2.3.1

### Removed

- **`specification_path` is gone from `massdriver_resource`.** It was
  deprecated and ignored in 2.3.0; nothing has read the bundle's
  `massdriver.yaml` since. Terraform drops the attribute from state on its
  own, so no action is needed. The only configs affected are ones that set
  it explicitly — documented for local provider testing only — which now
  fail with "Unsupported argument" instead of a deprecation warning.

## 2.3.0

`massdriver_resource` no longer decides what resource type it is. The API
resolves the type from the deployment's release pin and the resource's
`field`, so the provider sends only `name`, `field` and `resource` — and no
longer reads the bundle's `massdriver.yaml` at all.

### Deprecated

- **`specification_path` is ignored.** It only existed to point at the
  `massdriver.yaml` the provider parsed to look up the resource type;
  nothing reads that file now. The argument still validates and plans
  clean, so existing configs and state keep working, but it does nothing
  and will be removed in the next major version. Delete it when convenient.

### Upgrade notes

- **`resource_type` now always carries the resolved version**
  (`aws-iam-role@1.2.3`), where before it alternated between the
  `massdriver.yaml` value and the API's unversioned one depending on
  whether a refresh had run — that alternation is the bug fixed below. If
  you interpolate `resource_type` anywhere, expect `identifier@version`.

### Fixed

- **`massdriver_resource` is no longer recreated on every deploy.** The
  provider resolved `resource_type` from `massdriver.yaml` as a versioned
  string (`aws-iam-role@1.2.3`) and stored it in state, but the API's read
  returned the type without a version (`aws-iam-role`). Every refresh
  therefore looked like a change to `resource_type`, which was `ForceNew`,
  so terraform replaced the resource on each run. `resource_type` is now
  read straight from the API's `resource_type` field, which carries the
  resolved version, and is no longer `ForceNew` — a version change updates
  the resource in place. `field` is the only attribute that still forces
  replacement.

### Added

- **Resources on a release channel now follow it.** A version constraint
  like `~1` is resolved to a concrete version when the resource is written
  and never re-resolved on its own, so a resource created while the newest
  `~1` was `1.2.3` stayed there after `1.3.0` shipped. The API now reports
  that gap as `available_upgrade`, and a non-empty value makes the next plan
  an **in-place update** whose write moves the resource onto the new version.
  The plan names the version it is moving to — `aws-vpc@1.2.3 ->
  aws-vpc@1.3.0` — rather than showing an unexplained "(known after apply)".
  Resources already on the newest version in range plan nothing.
- **`available_upgrade`** (read-only) on `massdriver_resource`: the pending
  version, empty when there is none.

## 2.2.0

API key and deployment token auth now work side by side. Each API surface
authenticates with the credential it requires, instead of a deployment token
in the environment shadowing an API key.

### Upgrade notes

- **`decommission_protection` is sent on every apply, so an environment
  protected out of band will be unprotected.** If someone enabled
  decommission protection in the console and the environment's terraform
  config doesn't set `decommission_protection = true`, the next apply turns
  it off — the field defaults to `false` and omitting it means `false`, not
  "leave whatever is set". Before upgrading, add
  `decommission_protection = true` to any environment that should keep it.
  `separation_of_duty` behaves the same way.

### Fixed

- **An API key is no longer ignored when a deployment token is present.**
  Each resource authenticates with the credential its class requires:
  platform resources take an API key or PAT, and provisioning resources
  (`massdriver_resource`, `massdriver_instance_alarm`) take the
  `MASSDRIVER_DEPLOYMENT_ID` + `MASSDRIVER_TOKEN` pair the platform injects
  into a bundle deployment. Previously the SDK's resolver preferred the
  deployment token whenever both were set — even when the API key was set
  explicitly in the provider block — so platform resources failed with
  permission errors inside a bundle deployment with no way to opt out.
- **Using a platform resource without an API key now says so.** It fails
  at plan time with a diagnostic naming the resource and how to supply
  credentials, instead of attempting the call with a deployment token and
  returning a server-side permission error. Neither credential is required
  to configure the provider, so a bundle carrying only a deployment token —
  the usual case — is unaffected: provisioning resources work with no API
  key present.
- **`url` set in the provider block now reaches `massdriver_resource`.** It
  was previously read from `MASSDRIVER_URL` only for that resource.
  `organization_id` still comes from the environment there.

### Added

- **`separation_of_duty` and `decommission_protection` on
  `massdriver_environment`.** `separation_of_duty` requires a deployment
  proposal to be approved by someone other than the proposer;
  `decommission_protection` blocks decommissioning the environment and its
  instances. Both are optional and default to `false`. Neither is
  `Computed`: like `attributes`, omitting one means `false` rather than
  "leave whatever is set", so an out-of-band change in the console is
  reverted on the next apply. Note that turning on
  `decommission_protection` makes `terraform destroy` fail until it is
  turned back off.

### Changed

- **`attributes` is now optional** on `massdriver_project`,
  `massdriver_environment`, `massdriver_component`, and
  `massdriver_oci_repository`. Omitting it means "no attributes", exactly
  as `attributes = {}` did. Drift behavior is unchanged — attributes drive
  permissions, so console edits are still reverted on the next apply, and
  that now includes attributes added out of band to a resource whose
  config omits the field.

### Removed

- **Unprefixed environment variables are no longer honored.** Via the SDK
  bump, bare `API_KEY`, `TOKEN`, `URL`, `ORG_ID`, `ORGANIZATION_ID`,
  `PROFILE`, `DEPLOYMENT_ID`, and the `BUNDLE_*` / `INSTANCE_ID` /
  `STEP_PATH` names are ignored; only the `MASSDRIVER_`-prefixed forms are
  read. They were silently accepted as fallbacks before, so a generic
  `TOKEN` or `URL` in the environment could configure the provider by
  accident. If any pipeline relied on the unprefixed names, add the prefix.

### Internal

- Massdriver Go SDK bumped to v0.3.2, which makes deployment-token auth
  opt-in per client (`massdriver.WithDeploymentTokenAuth`) rather than an
  ambient default. The provider relies on that selection instead of
  resolving credentials itself.

## 2.1.1

`massdriver_resource` now treats the bundle's `massdriver.yaml` as the
single source of truth for a resource's type, resolved at plan time. This
adds support for versioned resource types: bumping a resource's version in
`massdriver.yaml` — with no other config change — now plans a replacement.
Previously a type change in the yaml was silently ignored until some other
attribute happened to change.

### Changed

- **`resource_type` is resolved at plan time** from
  `resources.<field>.resource_type` in `massdriver.yaml`, falling back to
  the legacy `artifacts.properties.<field>.$ref`. The value stored in
  state no longer takes precedence, so type changes in the yaml always
  surface in the plan. Because `resource_type` forces replacement, a
  version bump destroys and recreates the resource.
- **Resource types are canonically bare.** Org qualifiers
  (`<org>/aws-vpc`) are stripped from yaml values and from API responses;
  versions are preserved (`aws-vpc@2.0.0`). This also fixes a perpetual
  replacement diff caused by the API echoing org-qualified types back
  into state.

### Removed

- **`schema_path`** and the client-side JSON Schema validation of
  `resource` against `schema-artifacts.json`. Validation is handled
  server-side. The attribute was defaulted-only (never user-set) and its
  removal is state-safe — existing states are upgraded automatically. If
  you referenced `massdriver_resource.*.schema_path` in an expression,
  remove the reference.

### Internal

- Massdriver Go SDK bumped to v0.2.19; project, environment, and component
  updates migrated to its new partial-update (pointer-field) inputs. No
  user-facing change.

## 2.0.0

v2.0.0 is the **platform-management release**. The provider now manages
the Massdriver platform's first-class entities — projects, environments,
components, groups, policies, and resources — alongside the
deployment-side resources that have always been here.

Internally, the provider now uses the
[Massdriver Go SDK](https://github.com/massdriver-cloud/massdriver-sdk-go)
for every API call (GraphQL platform surface + deployment-token REST
surface), replacing the bundled genqlient client. No user-facing impact
beyond what's listed below.

### Breaking changes

- **Removed** `massdriver_artifact`. Use `massdriver_resource`. The v1.4
  bridge release introduced `massdriver_resource` specifically as the
  migration path — if you skipped v1.4, see the v1.4.X entry below for the
  side-by-side mapping.
- **Removed** `massdriver_package_alarm`. Use `massdriver_instance_alarm`.
  Same v1.4 migration path applies.

### Added

New top-level platform resources, all backed by GraphQL via the SDK:

- **`massdriver_project`** — top-level project (architecture blueprint
  container).
- **`massdriver_environment`** — deployment context within a project
  (prod, staging, etc.).
- **`massdriver_component`** — bundle slot in a project's blueprint,
  sourced from an OCI repository.
- **`massdriver_group`** — custom access-control group (built-in groups
  are platform-managed and not exposed here).
- **`massdriver_group_policy`** — ABAC policy attached to a group. Each
  policy grants (`ALLOW`) or blocks (`DENY`) one or more actions on
  resources matching the conditions; `DENY` wins.
- **`massdriver_imported_resource`** — register an existing cloud asset
  not managed by a Massdriver bundle, so other components can connect to
  it. Counterpart to `massdriver_resource` (which is for bundle-emitted
  resources).
- **`massdriver_oci_repository`** — manage repositories in the Massdriver
  OCI catalog. `artifact_type = "BUNDLE"` today; resource-type and
  provisioner repositories are planned and will be selectable via the
  same field.

`massdriver_resource` and `massdriver_instance_alarm` continue from v1.4,
now backed by the SDK rather than the in-tree genqlient client.

### Migration from v1.x

If you're upgrading from v1.0–v1.2 directly to v2.0, you must migrate off
`massdriver_artifact` and `massdriver_package_alarm` first. The cleanest
path is to bounce through v1.4 (which ships both old and new resources), 
 apply the migration, then upgrade to v2.0.

## 1.4.X

v1.4.X is a **bridge release**. The two new resources (`massdriver_resource`,
`massdriver_instance_alarm`) land alongside the two existing ones
(`massdriver_artifact`, `massdriver_package_alarm`), which are now deprecated
but remain fully functional. v2.0 removes the deprecated resources entirely.

You should migrate your bundles to the new resources at your own pace before
upgrading to v2.0.

### Added

- **`massdriver_resource`** — replaces `massdriver_artifact`. Only
  usable inside a Massdriver bundle deployment; fast-fails with a clear error
  when run with non-deployment credentials.

- **`massdriver_instance_alarm`** — replaces `massdriver_package_alarm`. Backed
  by GraphQL, so it works inside *or* outside a bundle deployment.

### Changed

- **`massdriver_package_alarm`** is marked deprecated via `DeprecationMessage`.
  Create/Read/Update/Delete remain fully functional. Will be removed in v2.0.

- **`massdriver_artifact`** is marked deprecated via `DeprecationMessage`.
  Create/Read/Update/Delete remain fully functional. Will be removed in v2.0.

### Migration Guide

Do **not** manage the same record via both the old and new resources
simultaneously — terraform won't detect the conflict and the two will fight
over state. Migrate by renaming.

#### `massdriver_artifact` → `massdriver_resource`

```hcl
# Before (v1.x)                                # After (v1.4+)
resource "massdriver_artifact" "vpc" {         resource "massdriver_resource" "vpc" {
  field    = "vpc"                               field    = "vpc"
  name     = "My VPC"                            name     = "My VPC"
  artifact = jsonencode({...})                   resource = jsonencode({...})
}                                              }
```

- Rename the resource type from `massdriver_artifact` to `massdriver_resource`.
- Rename the `artifact` argument to `resource`.
- Drop `provider_resource_id` and `type` — they no longer
  exist.

#### `massdriver_package_alarm` → `massdriver_instance_alarm`

```hcl
# Before (v1.x)                                       # After (v1.4+)
resource "massdriver_package_alarm" "high_cpu" {      resource "massdriver_instance_alarm" "high_cpu" {
  package_id        = "..."                             # instance_id defaults from env in bundles;
  cloud_resource_id = "..."                             # set explicitly outside deployments.
  display_name      = "..."                             cloud_resource_id = "..."
  period_minutes    = 5                                 display_name      = "..."
  threshold         = 80                                period            = 300   # SECONDS, not minutes
  comparison_operator = "GreaterThanThreshold"          threshold         = 80
  metric {                                              comparison_operator = "GreaterThanThreshold"
    name = "..."                                        metric {
    namespace = "..."                                     name = "..."
    statistic = "Average"                                 namespace = "..."
    dimensions = { ... }                                  statistic = "Average"
  }                                                       dimensions = { ... }
}                                                       }
                                                      }
```

- Rename the resource type from `massdriver_package_alarm` to
  `massdriver_instance_alarm`.
- Rename `period_minutes` → `period` and **multiply the value by 60**
  (`period` is seconds, not minutes).