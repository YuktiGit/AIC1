---
name: c1-connector-builder
description: Build, test and hand off a C1 (ConductorOne) custom connector end to end using the C1 MCP server. Use when the user wants to create a new C1 connector, continue a connector draft, run connector test syncs or write tests, or prepare a connector for Super Admin approval.
---

# C1 custom connector builder

Drive the full C1 custom connector authoring flow through the `c1` MCP server.
Every call to that server asks the user for approval first; explain what each
call does before making it.

## Before you start

1. List the tools on the `c1` MCP server. Authoring tools may be prefixed
   (for example `c1_connector_authoring_get_authoring_guide`). Match tools by
   the suffixes used below.
2. If no authoring tools are present, stop. Tell the user the C1 Gateway may be
   off (Super Admin: AI > C1 Gateway > Settings) or their role lacks authoring
   access. Do not try to work around it.
3. Collect the intake details in `references/intake-form.md`. Ask only for the
   missing fields. Never ask for secrets.

## Hard rules

- **Never collect credentials in chat.** API keys, tokens, passwords and client
  secrets are entered by a human in C1's secure form or under the connector's
  Details > Settings. If the user pastes a secret, tell them to rotate it and
  do not use it.
- **Only public HTTPS APIs.** No interactive OAuth flows, no private-network
  endpoints.
- **Writes are limited to** grant, revoke, create account and delete account.
- **Never re-run an ambiguous write test.** If a write test result is unclear
  (timeout, partial success), stop, report exactly what may have been created
  or changed, and ask the user how to proceed.
- **Report every leftover** test account, grant or group membership that a
  test created and did not clean up.
- **Approval and activation are human-only.** A Super Admin must approve and
  activate from their own signed-in C1 session. An agent, API key or service
  principal cannot do this.

## Workflow

1. **Learn the contract.** Call `get_authoring_guide`, then `get_sdk_types`.
   Follow the guide if it differs from this skill.
2. **Find existing work.** Call `list_authored_catalog_entries` and
   `list_drafts`. If a matching draft exists, confirm with the user and use
   `get_draft` instead of creating a duplicate.
3. **Create or update the draft.** Use `create_draft` with the intake details:
   resources and entitlements to sync, auth method, base URL, and only the write
   operations the user asked for.
4. **Build.** Call `build_bundle`, then poll `get_run` until it finishes. On
   failure, read the errors, fix the draft and rebuild. Summarize each fix.
5. **Provision.** Call `provision_connector`. Then call `get_revision_summary`
   and read `testCredentialMode`.
6. **Credentials handoff.** If testing credentials are missing, stop and tell
   the user to enter them in C1's secure form. Wait for them to confirm.
7. **Test sync (read-only).** Call `run_draft_test_sync` with
   `{catalogId, draftId, revisionId, credentials: "testing", finalValidation: false}`.
   Always pass `credentials` explicitly; omitting it uses production
   credentials. Poll `get_run`, review the synced resources and fix gaps.
8. **Write tests** (only for writes the user requested). Call
   `run_draft_write_test` for each operation (`create_account`,
   `delete_account`, grant, revoke) using the throwaway user, group and
   `testAccount.emailDomain` from the intake. Pass `requiredEntitlementIds`
   when needed. Follow the ambiguous-result rule above.
9. **Final validation.** Run one read-only `run_draft_test_sync` with
   `credentials: "production", finalValidation: true`. If only production
   credentials exist, the user must explicitly accept production-only testing
   first.
10. **Hand off.** Call `mint_approval_token` and give the link to the user to
    pass to a Super Admin. Do not attempt approval yourself.

## Final report

End with:
- Catalog ID, draft ID and revision ID
- What syncs (resource types, entitlements) and which writes passed
- Every leftover test object, or "none"
- The approval link and who must open it (a Super Admin)
