# Connector intake form

Collect these before creating a draft. **Do not collect secrets here.**
Credentials are entered by a human in C1's secure form.

| # | Field | Example | Required |
|---|-------|---------|----------|
| 1 | Application name | Acme HR | Yes |
| 2 | API docs or OpenAPI spec URL | https://api.acme.com/openapi.json | Yes |
| 3 | API base URL (public HTTPS) | https://api.acme.com/v2 | Yes |
| 4 | Auth method (no interactive OAuth) | API key header / bearer token / OAuth client credentials / basic | Yes |
| 5 | Resources to sync | users, groups, roles | Yes |
| 6 | Entitlements / memberships to sync | group membership, role assignment | Yes |
| 7 | Write operations needed | none / grant / revoke / create account / delete account | Yes |
| 8 | Sandbox or test tenant available? | yes / no | Yes |
| 9 | Test account email domain | test.acme.com | If writes |
| 10 | Throwaway test group or role | c1-connector-test | If grant/revoke |
| 11 | Throwaway test user | c1-test-user@test.acme.com | If grant/revoke |
| 12 | Rate limits or pagination notes | 100 req/min, cursor pagination | No |
| 13 | Owner / contact for this app | name, team | No |

If field 8 is "no", warn that testing will use production credentials and
requires explicit acceptance before final validation.
