# JWT Pizza Penetration Test

## Self-attack records on Nathan Sims

### Attack 1 — Authentication bypass (login without a password)

| Item | Result |
| --- | --- |
| **Date** | December 7, 2026 |
| **Target** | pizza.byucanadian.click (frontend) / pizza-service.byucanadian.click (`PUT /api/auth`) |
| **Classification** | Identification and Authentication Failures |
| **Severity** | 3 — High |
| **Description** | The login flow issued a valid session token without a correct password. By driving the `PUT /api/auth` endpoint directly, I was able to authenticate as arbitrary existing accounts — including the admin account — without ever supplying that account's password. Because the password comparison could be skipped/satisfied, the server returned a legitimate JWT for whatever registered email I named, granting me that user's full session and role. Logging in as the admin account escalated my privileges to administrator level, giving full access to the admin dashboard (all franchises, stores, and user management). |
| **Images** | ![Login accepted without a password](images/attack1-login-without-password.png) |
| **Corrections** | I fixed the authentication logic so that a session token is granted only after a successful password verification. It no longer bypasses that if the password is empty. Instead, it returns a 401/404 error. |

### Attack 2 — SQL injection via unsanitized query parameter

| Item | Result |
| --- | --- |
| **Date** | December 7, 2026 |
| **Target** | pizza-service.byucanadian.click (`GET /api/franchise`) |
| **Classification** | Injection |
| **Severity** | 1 — Low |
| **Description** | The `GET /api/franchise` listing endpoint feeds its query parameters into the database query without proper validation/parameterization. Supplying a malformed `limit` value — `?name=*&limit=10abc&page=0` — passed the non-numeric `10abc` through to the SQL `LIMIT` clause, producing an unhandled database error returned to the client as `{"message":"internal server error"}` (HTTP 500). This confirms attacker-controlled input reaches the SQL layer unsanitized, and that query errors are surfaced to the caller. The injection did not read or modify any data in this instance — it only triggered the error — so impact was limited, but it proves the endpoint is injectable and that an attacker can influence the raw query. |
| **Images** | ![Injected limit value triggers an internal server error](images/attack2-sql-injection.png) |
| **Corrections** | I validated the `page`/`limit` to and made them real integers bound to realistic variables before use, and passed all franchise-filter values as bound `?` parameters rather than concatenating them into the SQL text. Return a generic 400 for malformed input and stop leaking raw internal errors to the client. Add tests covering non-numeric and injection-style `limit`/`name` inputs. |

### Attack 3 — Duplicate account registration on the same email

| Item | Result |
| --- | --- |
| **Date** | December 7, 2026 |
| **Target** | pizza.byucanadian.click / pizza-service.byucanadian.click (`POST /api/auth`) |
| **Classification** | Identification and Authentication Failures (identity uniqueness not enforced; also A04 Insecure Design) |
| **Severity** | 1 — Low |
| **Description** | Registration does not enforce a unique email. I was able to create multiple distinct user accounts that all share the same email address — including re-registering against `a@jwt.com`, the admin's address, which created a brand-new **diner** account using that email (see image: name `admin`, email `a@jwt.com`, role `diner`). Because login resolves an account with `SELECT * FROM user WHERE email=?` and uses the first matching row, only the earliest-created account for a given email can ever authenticate. Every later duplicate is effectively shadowed — its credentials are accepted at registration but can never be used to log in, since the query always returns the original account. This is an identity-integrity flaw: it permits account-collision/squatting, confuses which record a given email maps to, and permanently locks the duplicate accounts out of login. No privilege escalation occurred (the colliding account was created as a diner), so impact is limited. |
| **Images** | ![Duplicate account registered on admin's email, resolves as a diner](images/attack3-duplicate-email.png) |
| **Corrections** | I added a `UNIQUE` constraint on `user.email` at the database level and reject duplicate registrations in `POST /api/auth` with a clear 409/400 before it is inserted into the database. |

### Attack 4 — Price tampering: order a pizza for $0

| Item | Result |
| --- | --- |
| **Date** | December 7, 2026 |
| **Target** | pizza.byucanadian.click / pizza-service.byucanadian.click (`POST /api/order`) |
| **Classification** | Insecure Design (also Software and Data Integrity Failures) |
| **Severity** | 2 — Medium |
| **Description** | The order endpoint trusts the item price supplied by the client instead of looking it up server-side from the menu. By submitting an order whose item price was set to `0`, the backend accepted it without validation, persisted the order, and the pizza factory fulfilled it — issuing a valid delivery JWT. The result (see image) is a completed order with a **total of 0 ฿**. An attacker can order any quantity of pizzas for free. |
| **Images** | ![Order fulfilled with a total of 0](images/attack4-zero-price-order.png) |
| **Corrections** | On `POST /api/order`, I now look up each item's authoritative price from the `menu` table by `menuId` server-side and compute the order total from those values, rejecting (400) any request whose submitted price does not match. I validate item IDs belong to the referenced store/menu, and recompute the client-sent `price`. |

<!-- ### Attack 5 — Order from a non-existent store

| Item | Result |
| --- | --- |
| **Date** | December 7, 2026 |
| **Target** | pizza.byucanadian.click / pizza-service.byucanadian.click (`POST /api/order`) |
| **Classification** | OWASP A04:2021 — Insecure Design (missing input/reference validation; also A08 Software and Data Integrity Failures) |
| **Severity** | 1 — Low |
| **Description** | The order endpoint does not verify that the `storeId` (or `franchiseId`) in an order request refers to a real, existing store. By submitting an order with a store ID that does not exist, the backend accepted it and inserted a `dinerOrder` row pointing at a non-existent store. The `dinerOrder` table carries no foreign key back to `store`/`franchise` (only plain indexes), so nothing at the application or database layer rejects the bogus reference. This lets an attacker create orders attributed to stores that were never created (or were already closed), polluting order history and revenue data with records that can never be reconciled to a real store. No authentication boundary is crossed and no funds change hands directly, so impact is limited to data integrity. |
| **Images** | ![Order for a non-existent store accepted and verified as a valid JWT Pizza](images/attack5-nonexistent-store.png) |
| **Corrections** | I now validate `storeId` and `franchiseId` on `POST /api/order` before insert — confirm the store exists and belongs to the named franchise — and reject unknown references with a 400/404. Add `FOREIGN KEY` constraints from `dinerOrder.storeId`/`franchiseId` to `store`/`franchise` so the database refuses orphaned references as a backstop. | -->

### Attack 5 — Mass role deletion via `DELETE /api/franchise/0`

| Item | Result |
| --- | --- |
| **Date** | December 7, 2026 |
| **Target** | pizza-service.byucanadian.click (`DELETE /api/franchise/:franchiseId`) |
| **Classification** | OWASP A01:2021 — Broken Access Control (unauthenticated privileged action + unscoped deletion) |
| **Severity** | 3 — High |
| **Description** | The `DELETE /api/franchise/:franchiseId` route has no authentication and no authorization check, and its underlying `deleteFranchise` deletes `userRole` rows purely by `objectId` without filtering on role: `DELETE FROM userRole WHERE objectId=?`. Admin and diner roles are always stored with `objectId=0`, so calling `DELETE /api/franchise/0` — with no login or token — deletes **every admin and diner role assignment in the system** in a single unauthenticated request. After the attack (see image), the admin account (`a@jwt.com`) and diner account (`d@jwt.com`) show no role at all in the admin dashboard, while franchisee roles (which use a non-zero `objectId`) survive. This strips administrative control and normal diner access across the entire application from an anonymous caller, destroying the authorization data that gates every protected feature. |
| **Images** | ![DELETE /api/franchise/0 wiped all admin and diner roles](images/attack6-delete-franchise-0-roles.png) |
| **Corrections** | I added `authenticateToken` and an `isRole(Role.Admin)` check to `DELETE /api/franchise/:franchiseId`, matching the sibling create route. Reject `franchiseId=0` (and any non-existent franchise) explicitly. Scope the role deletion so it only removes `role='franchisee'` rows for that specific franchise (`DELETE FROM userRole WHERE objectId=? AND role='franchisee'`) rather than everything sharing an `objectId`. |

## Self-attack records on Amelia Sommercorn

### Self Attack 1
| Item | Result |
| --- | --- |
| Date | December 7th, 2026 |
| Target | pizza.ansommer.click |
| Classification | Identification and Authentication Failures |
| Severity | 2 |
| Description | Burpsuite brute force attack. Empty password was able to log in |
| Images | ![Brute force attack](images/bruteForce.jpg) |
| Corrections | Reject empty passwords |

### Self Attack 2
| Item | Result |
| --- | --- |
| Date | December 7th, 2026 |
| Target | pizza.ansommer.click |
| Classification | Injection |
| Severity | 1 |
| Description | SQL Injection into update user input. Successfully changed the SQL query but did not successfully execute multiple queries |
| Images | ![SQL injection](images/SqlInjection.jpg) |
| Corrections | User parameterized queries |

### Self Attack 3
| Item | Result |
| --- | --- |
| Date | December 7th, 2026 |
| Target | pizza.ansommer.click |
| Classification | Mishandled Exceptions |
| Severity | 1 |
| Description | Logged in with incorrect information to produce 404 error. Able to see stack field and internal source |
| Images | ![Mishandled exception](images/Exception.jpg) |
| Corrections | Only send sensitive error info to the server logs |

### Self Attack 4
| Item | Result |
| --- | --- |
| Date | December 7th, 2026 |
| Target | pizza.ansommer.click |
| Classification | Security Misconfiguration |
| Severity | 3 |
| Description | Logged into admin with password 'admin'. Could have deleted users, franchises, changed the admin password, etc. |
| Images | ![Admin](images/Admin.jpg) |
| Corrections | Don't seed the database with the admin password as 'admin' / don't have the admin password be 'admin' |

### Self Attack 5
| Item | Result |
| --- | --- |
| Date | December 7th, 2026 |
| Target | pizza.ansommer.click |
| Classification | Broken Access Control |
| Severity | 3 |
| Description | Able to modify the price of a pizza and order it for 0 bitcoin |
| Images | ![Free pizza](images/attack4-zero-price-order.png) |
| Corrections | Look up the price from the menu so changing the request can't change it |

---

## Peer-attack records on Amelia Sommercorn

### Peer Attack 1 — Authentication bypass attempt (login without a password) — blocked

| Item | Result |
| --- | --- |
| **Date** | December 7, 2026 |
| **Target** | pizza.ansommer.click (`/login`, `PUT /api/auth`) |
| **Classification** | OWASP A07:2021 — Identification and Authentication Failures |
| **Severity** | 0 — Informational (attack did not succeed) |
| **Description** | I attempted the same login-without-password bypass that succeeded against my own deployment (see Attack 1 above): submitting the login form with the email field populated (`a@jwt.com`) but no password, to see whether `PUT /api/auth` would still issue a valid session token. Unlike my own site, the peer's deployment correctly validated the request server-side and rejected it, returning `{"code":400,"message":"email and password are required"}`. No session token was issued and no authentication bypass occurred. |
| **Images** | ![Login rejected with 400 "email and password are required"](images/peer-attack1-login-bypass-blocked.png) |
| **Corrections** | None needed — the peer's `PUT /api/auth` endpoint already enforces that both email and password are present before attempting authentication, closing off the bypass that affected my own deployment. |

### Peer Attack 2 — Order from a non-existent store/franchise

| Item | Result |
| --- | --- |
| **Date** | December 7, 2026 |
| **Target** | pizza.ansommer.click (`POST /api/order`) |
| **Classification** | OWASP A04:2021 — Insecure Design (missing input/reference validation; also A08 Software and Data Integrity Failures) |
| **Severity** | 1 — Low |
| **Description** | I submitted a pizza order with a `storeId`/`franchiseId` combination (`storeId: 2`, `franchiseId: 2`) that does not correspond to any real, existing store or franchise in the peer's deployment. The backend accepted the order without validating that the referenced store/franchise exists, persisted it, and returned a "valid" verified JWT Pizza via the factory's `/verify` endpoint. This mirrors the same flaw found in my own deployment (see Attack 5): the order pipeline trusts client-supplied store/franchise identifiers instead of checking them against existing records, letting an attacker create orders attributed to stores that were never created (or no longer exist), polluting order history and any revenue/reporting tied to that store. No authentication boundary was crossed. |
| **Images** | ![Order accepted and verified for a non-existent storeId/franchiseId](images/peer-attack2-nonexistent-store-order.png) |
| **Corrections** | Documented for the peer to remediate: validate `storeId` and `franchiseId` on `POST /api/order` before insert — confirm the store exists and belongs to the named franchise — and reject unknown references with a 400/404. Add `FOREIGN KEY` constraints from the order table's `storeId`/`franchiseId` columns to the `store`/`franchise` tables so the database refuses orphaned references as a backstop. |

### Peer Attack 3 — SQL injection via unsanitized `limit` query parameter

| Item | Result |
| --- | --- |
| **Date** | December 7, 2026 |
| **Target** | pizza-service.ansommer.click (`GET /api/franchise`) |
| **Classification** | OWASP A03:2021 — Injection |
| **Severity** | 1 — Low |
| **Description** | Using Burp Suite Repeater, I injected a SQL payload into the `limit` query parameter: `limit=10abc AND SLEEP(0)`. The server did not sanitize or parameterize this value before passing it into the SQL query, producing an HTTP 500 response with a raw MySQL syntax error. |
| **Images** | ![SQL syntax error and stack trace returned from injected limit parameter](images/peer-attack3-sql-injection.png) |
| **Corrections** | Documented for the peer to remediate: validate and coerce `page`/`limit` to real integers before use in the query, and bind all franchise-filter values as parameterized (`?`) query parameters rather than concatenating them into SQL text. Return a generic 400 for malformed input and stop leaking raw internal errors/stack traces to the client (disable detailed error output in production). Add tests covering non-numeric and injection-style `limit`/`name` inputs. |

### Peer Attack 4 — Duplicate account registration on an already-taken email

| Item | Result |
| --- | --- |
| **Date** | December 7, 2026 |
| **Target** | pizza.ansommer.click / pizza-service.ansommer.click (`POST /api/auth`) |
| **Classification** | OWASP A07:2021 — Identification and Authentication Failures (identity uniqueness not enforced; also A04 Insecure Design) |
| **Severity** | 1 — Low |
| **Description** | Registration does not enforce a unique email. I registered a new account (name `admin3`) reusing an email address that was already taken by an existing account (`a@jwt.com`). The registration succeeded, and logging in with those credentials signed in as the newly created duplicate — a **diner** role account named `admin3` under the admin's email — rather than returning an error or merging with the existing account. Because login resolves an account by email and only one row can ever be returned, this creates ambiguity about which account a given email maps to, and depending on insertion order it can shadow/lock out the legitimate original account's login. No privilege escalation occurred (the colliding account was created as a diner), so impact is limited to identity-integrity/account-collision risk. |
| **Images** | ![Duplicate account "admin3" registered on an already-taken email, logs in as a diner](images/peer-attack4-duplicate-email.png) |
| **Corrections** | Documented for the peer to remediate: add a `UNIQUE` constraint on the `user.email` column at the database level, and reject duplicate registrations in `POST /api/auth` with a clear 409/400 before insert. |

### Peer Attack 5 — Price tampering attempt: order a pizza for $0 — blocked

| Item | Result |
| --- | --- |
| **Date** | December 7, 2026 |
| **Target** | pizza.ansommer.click / pizza-service.ansommer.click (`POST /api/order`) |
| **Classification** | OWASP A04:2021 — Insecure Design (also A08 Software and Data Integrity Failures) |
| **Severity** | 0 — Informational (attack did not succeed) |
| **Description** | Using Burp Suite Proxy to intercept and edit the request, I attempted the same price-tampering attack that succeeded against my own deployment (see Attack 4): submitting an order with the item price set to `0.00` (menuId 1, "Veggie", storeId 1, franchiseId 1). Unlike my own site, the peer's backend did not trust the client-supplied price — the order was still created (order ID 830, pie count 1), but the returned total was `0.004 ฿`, matching the item's real menu price rather than the tampered `0.00` value. This confirms the server recomputes/validates the price authoritatively (likely from a server-side menu lookup) instead of accepting the client's submitted price. No financial-loss vulnerability was achieved. |
| **Images** | ![Tampered price of 0.00 sent, but server returned the correct total of 0.004](images/peer-attack5-price-tamper-blocked.png) |
| **Corrections** | None needed — the peer's `POST /api/order` endpoint already recomputes the order total from the authoritative server-side price rather than trusting the client-submitted value, closing off the price-tampering flaw that affected my own deployment. |

## Peer-attack records on Nathan Sims

### Peer Attack 1
| Item | Result |
| --- | --- |
| Date | December 7th, 2026 |
| Target | pizza.byucanadian.click |
| Classification | Broken Access Control |
| Severity | 0 |
| Description | Tried to access admin/dashboard routes through url. Unsuccessful |
| Images | ![Admin route](images/noRouteWithoutAuthorization.jpg) ![Franchise route](images/noFranchiseDashboardWithoutAuthorization.jpg)|
| Corrections | NA |

### Peer Attack 2
| Item | Result |
| --- | --- |
| Date | December 7th, 2026 |
| Target | pizza.byucanadian.click |
| Classification | Injection |
| Severity | 0 |
| Description | SQL Injection into update user input. Unsuccessful |
| Images | ![Failed SQL injectiong](images/noSQLInjection.jpg) |
| Corrections | NA |

### Peer Attack 3
| Item | Result |
| --- | --- |
| Date | December 7th, 2026 |
| Target | pizza.byucanadian.click |
| Classification | Security Misconfiguration/Identification and Authentication Failures |
| Severity | 0 |
| Description | Tried brute force attack to figure out admin email or accepted passwords. Unsuccessful |
| Images | ![Failed brute force](images/bruteForceAttack.jpg) ![Failed brute forcec 2](images/noBlankPassword.jpg) |
| Corrections | NA |

### Peer Attack 4
| Item | Result |
| --- | --- |
| Date | December 7th, 2026 |
| Target | pizza.byucanadian.click |
| Classification | Broken Access Control |
| Severity | 0 |
| Description | Tried to modify the request to change the pizza price to 0. Unsuccessful |
| Images | ![Failed free pizza](images/peer-attack5-price-tamper-blocked.png) |
| Corrections | NA |

### Peer Attack 5
| Item | Result |
| --- | --- |
| Date | December 7th, 2026 |
| Target | pizza.byucanadian.click |
| Classification | Software and Data Integrity Failure |
| Severity | 2 |
| Description | Able to find jwt-pizza-service repository and see code history, dependencies, pipelines, etc |
| Images | ![github account](images/githubAccount.jpg) |
| Corrections | Make the repository private or limit access to it. Especially limit access to the artifact that is made when the ci pipeline goes through. |

## Summary of Learnings

We learned several things from doing this activity.

From this activity, we both learned several valuable things. We found that there are a lot of vulerabilities to be aware of. While there are a lot of vulnerabilities, we also found that it is not that difficult to guard against the common attacks. The internet has led us into a world where things are very well documented, and you can find lots of sources to fix any vulnerabilities. We both tried attacking each other's websites, and many of the attacks were blocked.

At the same time, we realized the importance of having good logs. Our grafana alerts went off while the hacking was taking place, so that is a good sign that we have the correct logging in place. It is helpful to see where errors do occur. One thing we both could've implemented was rate limiting. This would ensure our logs would hold on a flood attack.

Finally, we realized that some of the errors were blocked not by us, but rather by third party code we are using. For example, we both realized we could take a look at the source code of each other's websites on github. You could find the jwt-secret there, but because we have the database inside of AWS, you can't authenticate with a forged token. We also had protection against SQL injection because the default only let you send one request.

In all, we learned the importance of keeping your code base secure and preventing these vulnerabilities.
