# course-catalog-api

Backend of the course catalog: FastAPI, SQLAlchemy, PostgreSQL, Alembic,
Strawberry GraphQL and JWT login with roles (Labs 4–9, Advanced Web Technologies).
Frontend: [YZ-AWT](https://github.com/37822-glitch/YZ-AWT).

## How to run

Requires Python 3.11+, PostgreSQL 16+, and Node.js for the frontend.
Once, as the PostgreSQL superuser:

```sql
CREATE ROLE catalog_app LOGIN PASSWORD 'change-me';
CREATE DATABASE course_catalog OWNER catalog_app;
```

From this backend repository, for a **new local installation**:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
python - <<'PY'
from pathlib import Path
import secrets
path = Path(".env")
path.write_text(path.read_text().replace("SECRET_KEY=", "SECRET_KEY=" + secrets.token_hex(32)))
PY
alembic upgrade head
psql -h localhost -U catalog_app -d course_catalog -v ON_ERROR_STOP=1 -f seed.sql
python seed_users.py
alembic check
fastapi dev main.py
```

The PostgreSQL password in the example is `change-me`, for local teaching only.
Adjust `DATABASE_URL` in `.env` to your PostgreSQL installation.
The generated signing key stays in ignored `.env`; `.env.example` has no key.
Settings reject a missing key or one shorter than 32 characters.
`ACCESS_TOKEN_MINUTES=15`; keep the frontend cookie lifetime of 900 seconds in sync.

For an existing installation, keep your `.env` and records: install dependencies,
add a generated `SECRET_KEY` if missing, and run `alembic upgrade head`.
Run `seed_users.py` once if you need the four demo accounts.
**Reseeding resets data:** `seed.sql` clears all four tables, including users;
after it always run `python seed_users.py`. The latter resets only users.
The scripts assume the seeded profiles have IDs 1–3.

REST documentation: [Swagger UI](http://localhost:8000/docs).
GraphQL editor: [GraphiQL](http://localhost:8000/graphql).
Swagger's Authorize button takes the e-mail in its username field.

Demo accounts, intentionally public classroom credentials:

| E-mail | Role | Password |
|---|---|---|
| admin@example.com | admin, no student profile | admin-demo-password |
| aigerim@example.com | student, profile 1 | aigerim-demo-pass |
| daniyar@example.com | student, profile 2 | daniyar-demo-pass |
| asel@example.com | student, profile 3 | asel-demo-password |

In the frontend repository:

```bash
npm ci
cp .env.example .env.local
npm run dev
```

Open [Log in](http://localhost:3000/login) in Chrome, Firefox or Edge.
These browsers support Secure cookies on localhost.
`/account` displays the authenticated e-mail and role and offers logout.
The browser submits a Server Action; only the Next.js server sends the Bearer
token to FastAPI. Tokens are not placed in localStorage or client props.

Lab 5/8 pages remain unchanged as instructed. Public course and My courses reads
still work. The older enrollment form does not forward the new session token;
its anonymous REST enrollment now returns 401. Log in/account is the frontend
scope of Lab 9; connecting all existing mutations is future work.

Run the supplied checks against a **disposable seeded database**, with the API
and database scripts using the same `DATABASE_URL`. In particular,
`try_access.py` deletes web-security enrollments before and after its cases.

```bash
python check_users.py
python try_auth.py
python try_tokens.py
python try_timing.py
python try_access.py
python try_errors.py
python try_graphql_access.py
python try_graphql.py
python try_n_plus_1.py
python measure.py
python scan_routes.py
python scan_graphql.py
python -m unittest discover -s tests
```

Verified on 2026-11-26 using a separate newly created
`course_catalog_lab9_check` database: migrations 0001 → 0002 → 0003, seed
6 courses / 3 students / 6 enrollments / 4 users, and no pending Alembic changes.
The existing main database was preserved (6 courses / 5 students / 6 enrollments)
and received migration 0003 and demo users.

Observed results: users 4/4, login 6/6, tokens 9/9, access matrix 14/14,
REST errors 5/5, GraphQL permissions 9/9, previous GraphQL checks 8/8.
Both authenticated N+1 probes use 4 SQL statements.
`measure.py` reports REST: 5 requests, 2 rounds, 1130 bytes, 5 SQL statements;
GraphQL: 1 request, 1 round, 339 bytes, 3 SQL statements.
Response sizes can vary with timestamps and data.
Existing backend tests: 38 passed; frontend: 26 passed, lint and production build passed.

## Access matrix

Observed from `try_access.py`: 14 of 14 as expected.
“—” means the administrator has no own student profile.

| Request | Anonymous | Student | Administrator |
|---|---|---|---|
| `GET /courses` | 200 | 200 | 200 |
| `GET /me` | 401 | 200 | 200 |
| `GET /enrollments` | 401 | 403 | 200 |
| `POST /enrollments`, for yourself | 401 | 201 | — |
| `POST /enrollments`, for another | 401 | 403 | 201 |

REST failures use the existing Problem Details handler, preserving
`WWW-Authenticate: Bearer` for 401. GraphQL field denials normally use HTTP 200
with top-level `errors`; an invalid token is rejected earlier with HTTP 401.
`UserOut` and GraphQL `User` explicitly exclude the password hash.

## Open spots

The two scanners intentionally leave these 16 surfaces open in the core lab.
REST reports 11 routes, 8 open; GraphQL probes 11 fields, 8 open.
A 404 or 422 is not an authentication denial: the request reached lookup or
validation. GraphQL mutations may report `userErrors` while still being open.

| Route or field | Verdict | How to close it |
|---|---|---|
| `GET /` | By design: public health message | Keep public; expose no operational secrets |
| `GET /courses` | By design: public catalog | Keep public; apply auth if catalog becomes private |
| `GET /courses/{id}` | By design: public course details | Same catalog policy |
| `POST /courses/{id}/like` | Hole: anyone can repeatedly inflate likes | Require a user and a unique user/course like |
| `POST /students` | Hole: anyone can create profiles | Restrict to admins or a controlled registration flow |
| `GET /students/{id}` | Hole: anyone can read another student's email | Require self or admin; return only allowed fields |
| `GET /students/{id}/enrollments` | Hole: anyone can read another student's courses | Apply self-or-admin ownership check |
| `GET /stats/courses` | By design: aggregate enrollment counts | Keep public if aggregates are approved; otherwise admin |
| GraphQL `courses` | By design: public catalog | Same policy as REST catalog |
| GraphQL `course` | By design: public course details | Same policy as REST course |
| GraphQL `student` | Hole: name and course history are public, although email is protected | Self/admin permission for profile reads |
| GraphQL `enrollments` | Hole: anyone can enumerate enrollments | Admin-only root or filter to current student |
| GraphQL `Course.enrollments` | Hole: public route to course rosters | Authorize/filter the type field, not just its root |
| GraphQL `Student.enrollments` | Hole: public route to another student's history | Self/admin permission on this type field |
| GraphQL `enroll` | Hole: anonymous callers can enroll any student | Share current-user/owner checks with REST |
| GraphQL `likeCourse` | Hole: anonymous repeated likes | Share authenticated unique-like policy with REST |

The inherited Lab 8 bonus `createStudent` is also still open; the supplied
11-probe scanner does not enumerate it. Restrict it together with REST
`POST /students` in a future authorization policy.
Lab 8's validation-to-Problem-Details bonus is also preserved: validation errors
already use `application/problem+json`, unlike the unextended lab starter.

## Threat table

| Where | What can break | How it is covered | How I checked |
|---|---|---|---|
| The login form | Password guessing; discovering registered emails | Generic 401/message; Argon2 verification even for unknown email; attempt limiting remains open | `try_auth.py`; experiment 2 |
| Passwords and the key | Plaintext passwords, weak/shared signing key, leaked hash | Salted Argon2id; key generated into ignored env; minimum key length; response schemas exclude hash | `check_users.py`; experiment 1; `/me` and GraphQL schema |
| Token and role | Forged/expired JWT, wrong issuer, stale privileges | Explicit HS256, required exp/sub/iss, signature/expiry/issuer checks; user and role fetched from DB | `try_tokens.py`; experiments 3–4 |
| Permissions on objects | Authenticated student acts for another; nested GraphQL bypass | REST owner check; admin dependency; permission on nullable Student.email; other surfaces listed above remain open | Access matrix; GraphQL access checks; experiments 5–6 |
| Cookie and Next.js | Script reads token; forged cookie bypasses proxy; cross-site request | HttpOnly, Secure, SameSite=Lax; Server Action origin checks; DAL verifies through API | Browser flags, empty document.cookie; experiment 7 |
| Logout and lifetime | Copied JWT keeps working after browser logout | Cookie deletion and 15-minute expiry only; no server revocation in core | Experiment 8: cookie gone, copied token still 200 |

Deliberately not closed:

- Login attempt limiting would use shared Redis counters with expiry and atomic
  updates across workers, combining account and source/IP budgets with backoff.
  A limit keyed only by email lets attackers lock out a victim; IP-only limits
  also punish shared networks and can be bypassed by distributed sources.
- For revocation I would add a per-user token version checked against the DB and
  increment it on logout/password reset. This needs a migration and changes to
  token issue/verification; it revokes all that user's sessions, not one device.
  Per-session revocation would instead need session IDs and stored session state.

## Experiment log

All deliberate weakening was temporary and restored. Backend variants ran in an
isolated TestClient process against the disposable database, so the listening
API retained its checks. The DAL variant was tested locally and immediately
restored. Timings are measurements on this machine, not guaranteed constants.

| No. | Experiment | What I saw | Cause | How I fixed it |
|---|---|---|---|---|
| 1 | Missing/short key; two hashes of one password | Both invalid settings rejected; hashes differ, both verify, wrong password fails; Argon2id m=65536,t=3,p=4; two hashes plus three verifies took 127.9 ms total | Settings validation; random salts; memory/work factors | Generated a local 64-hex-character key; retained recommended Argon2id |
| 2 | Login time with/without DUMMY_HASH, 40 requests each | Isolated HTTP medians without dummy: unknown 3.9 ms / known 36.8 ms; with dummy: 29.4 / 29.4 ms. Listening API: 28.9 / 29.1 ms | Early return reveals missing account; dummy performs equivalent hashing work | Restored unconditional verify with real or dummy hash |
| 3 | Nine tokens with signature verification disabled | Normal 9/9; weakened 3/9; edited sub and alg=none both returned admin 200 | Decoding without verification trusts attacker-controlled claims and bypasses normal checks | Restored algorithm/signature/issuer/expiry/required-claim checks; 9/9 |
| 4 | Change DB role while reusing the same token | Admin → student → admin: 200,403,200; student → admin → student: 403,200,403 | Authorization reads current database role | Restored original roles; kept DB lookup per request |
| 5 | Remove REST owner check | Matrix 13/14; Aigerim enrolled Daniyar with 201 | Login alone does not prove ownership | Restored can_access_student before service call; 14/14 |
| 6 | Root-only GraphQL permission; then non-null protected email | Root-only: 7/9, another email leaked and all 4 nested emails shown. Non-null: 7/9, profile/list data nulled. Restored: 9/9, 2 shown/2 hidden | Alternative graph paths bypass root checks; non-null errors propagate to nullable ancestors | Permission on Student.email with str-or-None |
| 7 | Forged session cookie; proxy alone | Full DAL: 307 to login; temporary proxy-only page: 200; restored: 307 | Cookie presence proves nothing about the signature | Kept verifySession at the account data read |
| 8 | Copy token, then log out | Cookie removed; account redirects to login; copied token still gives /me 200. Flags: HttpOnly, Secure, SameSite=Lax, path=/; document.cookie empty | Browser logout deletes its copy, not JWT validity | Kept requested 15-minute expiry; documented revocation as future work |

Browser checks also confirmed that a wrong password shows the generic error,
keeps the email, clears the password, and that a valid login displays the user
and role. The session cookie had about 898 seconds remaining immediately after
login, consistent with Max-Age=900.

Decoding a demo JWT without its key exposed sub, iss, iat and exp; exp minus iat
was 900 seconds. These claims are base64url-encoded, not encrypted: a signature
protects integrity, not confidentiality. Passwords or other secrets must never
be placed in the payload, and decoding without verification is not authentication.

A token in localStorage would be directly readable by page JavaScript and by an
injected script. HttpOnly prevents that direct cookie read, as the empty
document.cookie observation showed; it does not prevent an injected script from
making requests as the user, so it does not replace XSS prevention.

## Decisions

- **Read the role from the database.** A token carries the user ID, not a role
  snapshot. This costs one lookup per authenticated request, but changing a role
  affects the next request immediately without waiting for token expiry.
- **Protect a nullable GraphQL type field.** A student can be reached through
  several roots and relationships, so Student.email must enforce its own policy.
  Allowing null keeps permitted profile fields visible while the forbidden email
  becomes null with an error at its path.
- **Verify next to the data.** Proxy only redirects visitors without a cookie.
  Any string can satisfy that presence check; verifySession asks the API to
  validate the token and current user before rendering account data.

The core submission stays on `main`; the experiments below are on `lab9-extras`.

## Bonus

### Task 1: closed by default

Tested a router whose authentication dependency is inherited by every route:

```python
protected = APIRouter(dependencies=[Depends(get_current_user)])

@protected.get("/secret")
def secret():
    return {"ok": True}

app.include_router(protected)
```

Observed `GET /secret`: anonymous **401**, student **200**, admin **200**.
The anonymous response used Problem Details and `WWW-Authenticate: Bearer`;
both authenticated responses were `{"ok": true}`. `scan_routes.py` discovered
the route automatically, and did not classify it as open.

The demonstration `/secret` and its temporary router were removed after the
experiment, as required by the handout. The core routes are unchanged.

For the final project I would move enrollment operations, profile reads and
likes into protected routers, retaining additional self/admin checks and unique
likes. A router-level login check alone does not establish ownership or an admin
role. The health route, public course catalog, login and approved aggregate
statistics would remain outside it. Public student creation needs a separate
controlled registration policy, or an admin-only router.

### Task 2: upgrade outdated password hashes at login

`auth.authenticate` now calls `password_hash.verify_and_update`. It saves and
commits a replacement hash only when the user exists, the password is valid and
the library returns a new hash. Unknown users still verify the dummy hash.

Observed with Daniyar's demo account in a separate disposable database:

| Case | HTTP status | Stored hash |
|---|---|---|
| Initial weak hash | — | Argon2id `m=1024,t=1,p=1` |
| Wrong password | 401 | Unchanged |
| First correct login | 200 | Upgraded to `m=65536,t=3,p=4` |
| Second correct login | 200 | Unchanged; already current |
| Wrong password after upgrade | 401 | Unchanged |
| Unknown email | 401 | No user created or updated |

The update happens at login because this is when the application has the
plaintext password needed to compute a new hash. An old hash cannot be converted
to a stronger one without the password. Users who do not log in for years keep
their older hashes until their next successful login or a password reset.

The experiment restored the original hash and reran the demo-user seed in its
disposable database. The main database's passwords and records were preserved.
All 38 existing backend tests passed after this change. No migration is needed.
