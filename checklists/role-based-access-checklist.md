# Role-Based Access (RBAC) Test Checklist and Matrix (generic)

## Method
1. List every role and every feature/action.
2. For each role, mark what is **allowed** and **not allowed**.
3. Test the allowed actions (they work) and the forbidden ones (they are blocked) in the **UI**, by **direct URL**, and through the **API**.

## Example matrix (Y = allowed, N = blocked)
| Action | Admin | Manager | Staff | Viewer | Learner |
|---|---|---|---|---|---|
| View own profile | Y | Y | Y | Y | Y |
| Take a course | N | N | N | N | Y |
| Assign a course | Y | Y | Y | N | N |
| View reports | Y | Y | N | N | N |
| Manage billing | Y | N | N | N | N |
| Manage users | Y | Y | N | N | N |
| Delete a company | Y | N | N | N | N |

## Checklist
- [ ] Each role sees only the menu items it should
- [ ] Forbidden pages opened by URL return 403 or redirect (not the page content)
- [ ] Forbidden API calls with that role's token return 401/403
- [ ] A user cannot see or change another company's/user's data (change the ID in the URL or API)
- [ ] Changing a user's role takes effect (log out/in or token refresh) and removes old rights
- [ ] Removed or disabled users lose access immediately
- [ ] Session expiry and logout invalidate access
- [ ] Error messages do not reveal sensitive information

## How to report an access bug
Title: "<Role> can <action> but should not". Include role, steps (UI, URL or API call), expected (403), actual, and impact. Usually **High** or **Critical** severity.
