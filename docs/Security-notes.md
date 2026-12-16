# Security notes

## Route rules
- `/api/public/**`: open to everyone.
- `/api/admin/**`: ADMIN only.
- `/api/**`: USER or ADMIN.
- everything else: authenticated.

The admin rule comes first because Spring Security applies the first matching rule. If `/api/**` came first, a USER would also reach the admin routes.

## 401 vs 403
401: not authenticated (no or wrong credentials). 403: authenticated, but the role is not allowed.

## Password encoding
Passwords are hashed with BCrypt: one-way, salted and slow, so a database leak does not reveal real passwords.

## In-memory users
Two hard-coded users (student, admin). Fine for a lab, not for production: they are lost on restart, cannot be managed, and the credentials sit in the source code.

## Loading users from MySQL
Add a user entity (username, hashed password, role), a repository, and a custom UserDetailsService that loads from it. Passwords must be saved encoded.

## Test results
![401 - anonymous on /api/hello](screenshots/security-401.png)
![200 - student on /api/hello](screenshots/security-200.png)
![403 - student on /api/admin/report](screenshots/security-403.png)