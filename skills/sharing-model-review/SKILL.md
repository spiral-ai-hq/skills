---
name: sharing-model-review
description: "Builds one picture of who can see and edit what in a Salesforce org: organization-wide defaults, role hierarchy, sharing rules, permission sets, permission set groups, profiles and manual shares, traces why a user can access a record, and ranks over-exposure. Read-only. Use when the user asks \"who can see this record\", \"why can this user edit accounts\", \"review our sharing model\", \"Salesforce security review\", \"OWD audit\" or \"too many people have View All\"."
---

# Sharing model review

Use this to explain and audit record and object access in a Salesforce org. It changes nothing.

## Inputs

- Salesforce CLI (`sf`) authenticated to the org (production read-only is fine; a full-copy sandbox is better for heavy queries).
- Personas: job roles with what they should be able to see and edit, in the user's words ("Sales reps: own accounts read/write, others read-only; no access to HR cases").
- Objects in scope, and for a specific question, the user and the record ID.

## Step 1: retrieve

Org-wide defaults:

```bash
sf data query --target-org <alias> -q "SELECT QualifiedApiName, InternalSharingModel, ExternalSharingModel FROM EntityDefinition WHERE IsCustomizable = true" --result-format csv > owd.csv
```

Metadata (into a project directory with a manifest):

```bash
sf project generate manifest --metadata SharingRules --metadata Role --metadata PermissionSet --metadata PermissionSetGroup --metadata Profile --metadata Group --name sharing --output-dir manifest
sf project retrieve start --manifest manifest/sharing.xml --target-org <alias>
```

Object and system permissions per permission set (profiles are permission sets with `IsOwnedByProfile = true`):

```bash
sf data query --target-org <alias> --result-format csv -q "SELECT Parent.Name, Parent.IsOwnedByProfile, Parent.Profile.Name, SobjectType, PermissionsRead, PermissionsEdit, PermissionsDelete, PermissionsViewAllRecords, PermissionsModifyAllRecords FROM ObjectPermissions" > objperms.csv
sf data query --target-org <alias> --result-format csv -q "SELECT Name, IsOwnedByProfile, Profile.Name, PermissionsViewAllData, PermissionsModifyAllData FROM PermissionSet WHERE PermissionsViewAllData = true OR PermissionsModifyAllData = true" > allData.csv
sf data query --target-org <alias> --result-format csv -q "SELECT AssigneeId, Assignee.Name, PermissionSet.Name, PermissionSetGroup.DeveloperName FROM PermissionSetAssignment WHERE Assignee.IsActive = true" > assignments.csv
```

Field-level security for sensitive fields: `SELECT Parent.Name, SobjectType, Field, PermissionsRead, PermissionsEdit FROM FieldPermissions WHERE SobjectType = '<Object>'`.

## Step 2: trace one user's access to one record

1. Effective access: `SELECT RecordId, HasReadAccess, HasEditAccess, HasDeleteAccess, MaxAccessLevel FROM UserRecordAccess WHERE UserId = '<userId>' AND RecordId = '<recordId>'`.
2. Object permission: does any assigned permission set or the profile grant Read/Edit on the object? Any View All / Modify All on the object, or View All Data / Modify All Data? (These bypass sharing.)
3. Record sharing paths, in order: owner; role hierarchy (user's role above the owner's role, if "Grant Access Using Hierarchies" is on for the object); share records: `SELECT UserOrGroupId, AccessLevel, RowCause FROM <Object>Share WHERE ParentId = '<recordId>'` (for Account: `AccountShare` with `AccountAccessLevel`; custom objects: `<Object>__Share`). RowCause tells the path: `Owner`, `Rule` (sharing rule), `Manual`, `Team`, `Territory`, `ImplicitChild`/`ImplicitParent`, Apex sharing reasons. Then resolve groups to members (`GroupMember`, nested groups, role-and-subordinates groups).
4. Name every path that grants access. The user's effective access is the most permissive.

## Step 3: audit checks

Flag, with counts of affected active users:

- Objects with Public Read/Write (or Public Read Only) OWD that hold sensitive fields (personal data, compensation, health, financial, legal).
- View All / Modify All on an object, and View All Data / Modify All Data, granted outside admin personas.
- Sharing rules that share to "All Internal Users", large public groups, or role-and-subordinates at the top of the hierarchy.
- Profiles/permission sets granting Edit or Delete where personas need Read.
- Manual shares and Apex shares on sensitive objects (count by owner).
- External OWD more open than needed (Experience Cloud users).
- Field-level security: sensitive fields readable by non-owning personas.

## Step 4: intended vs actual

Per persona and object, compare the user's description with what the configuration grants. Pick a representative active user per persona (by profile/permission set assignment) and verify with `UserRecordAccess` on 2 to 3 sample records.

## Output

```
# Sharing model review · <org> · <date>
## Access matrix (actual; intended in brackets where different)
| Persona | Object | OWD | Object perms (CRED/VA/MA) | Record access paths | Effective | Intended | Gap |

## Over-exposure findings (ranked by sensitivity × users affected)
| # | Finding | Object | Granted via | Active users affected | Risk | Suggested change |

## Access trace (if asked): <user> → <record>
| Path | Detail | Access level |
```

Suggested changes are for the admin to make after review; do not deploy any metadata.
