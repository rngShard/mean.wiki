Users are persisted in a separate collection `users`.
To create users, a new entry has required attributes of _username_, _email_ and _password_.
Upon creation, a new user-document has as attributes _hashedPassword_ (via `bcrypt.hashSync`) instead of a plain-text password, _createdAt_ date as well as an array called _roles_.

Each user can have any number of roles held in the array _roles_ from the following enum-values (ascending in 'strength'):
- `[none]`
  - newly added users do not yuet have any roles assigned
- `verified`
  - users that registered themselves and verified their email-adresse
- `trusted`
  - ...
- `admin`
  - ...
- `system`
  - assigned only to upon app-deployment created admin- and test-account
  - cannot be deleted in UserMgmt and provide e.g. entry-point to application
  - are blacklisted for tracking in monitoring section


These roles in frontend-application context are assigned to boolean flags of e.g. _isRegistered_, _isAdmin_ etc. (-> `auth.service.ts:setUser`).

Note that throughout the app, different (mat-)icons identify differently classified users: admins have the *face*-icon, non-admin yet still trusted users have *account_circle*, non-admin non-trusted yet activated users have *account_box* and non-admin non-trusted non-activated have *assignment_ind*.