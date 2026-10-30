# Account lifecycle

**Who this is for:** admins creating, resetting, and offboarding users; IT aligning SSO emails.  
**What you will achieve:** every person has exactly one app role, can sign in (password and/or SSO), and is removed cleanly when they leave.

*Verified against:* Admin → Users CRUD; SSO link-only behaviour; admins cannot be deleted while they still have the `admin` role.

**Done when:** a new hire signs in on day one with a role, and a leaver can no longer authenticate (account deleted or demoted+deleted per policy).

---

## Facts to know

- **No self-registration** in commercial installs (`ALLOW_REGISTRATION=false`).  
- **No soft-disable** flag today — offboard by deleting the user (after demoting admins if needed).  
- SSO signs in **existing** users only (match by email, case-insensitive) — [[SSO-Google-and-Microsoft]].  
- Users with **no** app role get **403** on the web app and cannot obtain a working API token — [[Roles-and-permissions]].  
- **History** retains actor identity on past changes after a user is removed.  
- Product rule: users who currently have the **`admin` role cannot be deleted** in the UI (`403`). Demote them to another role first if policy allows deletion, or leave the account and rotate credentials as break-glass only with extreme care.

---

## Create a user (Admin)

1. Sign in as an administrator.  
2. Open **Admin → Users → Create**.  
3. Enter name, email (must match IdP email if they will use SSO), temporary password, theme, **one** role, and **Departments**.  
4. Save. Share the URL and whether they use password or SSO.  
5. Ask them to change the password on first login (Profile) if they will use password day-to-day.

![Admin Users list used to create and manage accounts](images/admin-users.png)

**Password rules:** ≥8 characters, one uppercase letter, and one number **or** symbol.

**Done when:** the user signs in and reaches the dashboard (or **Repairs**, for an external repairer) without 403.

First host admin can also come from `php artisan app:install` — [[Deploy-Ubuntu-Nginx]]. Rotate that password immediately.

---

## Assign or change role (Admin)

1. Admin → Users → edit the person.  
2. Set **Role** to **Administrator**, **Inventory manager**, **Scanner**, **External repairer**, or a custom role.  
3. Tick **Departments** for non-admins. The form says they only see operational data in assigned departments. For an administrator, those boxes match **Profile → Departments to show** (clear all = every department).  
4. Save.

Prefer least privilege. External repairers only see assigned repairs ([[Repairs-and-spares]]). Preview features for non-admins are ticked on the role — [[Preview-features]].

---

## Reset password (Admin)

1. Admin → Users → edit.  
2. Enter a new password meeting complexity rules (leave blank to keep the current password).  
3. Save. Communicate out-of-band.

Locked out after too many attempts: wait for throttle, then reset. SSO users can still use IdP sign-in if enabled.

---

## Bind SSO (Admin + IT)

1. IT configures IdP + `.env` — [[SSO-Google-and-Microsoft]].  
2. Admin ensures **Allowed email domains** includes the user’s domain.  
3. User record email **exactly** matches what Google/Entra returns.  
4. User clicks Continue with Google/Microsoft once.

**Done when:** SSO login reaches the dashboard; password still works for break-glass if you keep it.

---

## Offboard (Admin)

There is no “disable” switch.

### Recommended order

1. Revoke any Sanctum API tokens the person held (`DELETE /api/auth/token` while they are signed in, or delete `personal_access_tokens` rows — IT).  
2. Rotate/revoke guest stock QR tokens they printed if relevant — [[Module-Stock-consumables]].  
3. If they are an **admin**: either keep a successor admin, then **change their role** away from `admin`, then delete — or leave as dormant only if policy forbids deletion (still rotate password / remove from IdP allow-lists).  
4. If they are not an admin: **Admin → Users → Delete**.  
5. Remove from IdP groups / disable Google/Entra account per org process.  
6. Confirm they cannot sign in (password and SSO).

**Done when:** login fails; API tokens gone; printed guest QR risk reviewed.

---

## API / integration accounts

Prefer a named service user with the minimum role that can call the routes you need (often **Scanner** or **Inventory manager**, or a custom role). **External repairer** cannot obtain an API token. Treat Bearer tokens like passwords — [[REST-API]]. Offboard by deleting the user and regenerating tokens for replacements.

---

## Related

* [[Roles-and-permissions]]
* [[SSO-Google-and-Microsoft]]
* [[Quickstart-Admin]]
* [[Security-hardening]]
* [[Data-privacy-and-retention]]
* [[Onboarding-checklist]]
