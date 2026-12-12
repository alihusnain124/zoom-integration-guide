# Creating Zoom meetings from your backend (Server-to-Server OAuth)

A practical guide to letting a backend service create, update and delete Zoom meetings on its own, with no user clicking "Sign in with Zoom". It covers:

- the Zoom account and host user you need;
- how to create and activate the Zoom app, including the seven scopes;
- the API calls, in the order you make them;
- time zones, alternative hosts and licensing;
- the errors you will most likely hit, and what each one means.

The examples use plain HTTP, so they work from any language.

---

## 1. How it fits together

```
Your backend ──(1) client id + secret──▶ zoom.us/oauth/token ──▶ access token (1 hour)
     │
     └──(2) Bearer token──▶ api.zoom.us/v2 ──▶ users, meetings
```

- **Server-to-Server OAuth** is the Zoom app type for backend jobs. It gets an access token straight from your account credentials, with no browser redirect and no refresh token.
- Every meeting is created **for a Zoom user** in your account, called the **host**. The meeting shows up in that user's Zoom calendar, and they (or an alternative host) start it.
- The access token lasts **one hour**. Cache it and fetch a new one shortly before it expires.

---

## 2. The host account

Decide which Zoom user will host the meetings. Two common setups:

| Setup | How it works | Good for |
|---|---|---|
| **One shared host** | A single licensed account (e.g. `classes@yourdomain.com`) hosts every meeting. The people who run each session are added as **alternative hosts**. | Many meetings, rotating presenters, one bill. |
| **Per-person host** | Each presenter hosts their own meetings. Every presenter needs their own Zoom user in your account. | Presenters who manage their own Zoom. |

Requirements for the host:

- **It is a user in the same Zoom account as the app.** The app can only act on users in its own account.
- **It is licensed** (user type 2, "Licensed") if meetings must run longer than 40 minutes or need paid features. Basic (free) users can host, but meetings with three or more people end after 40 minutes.
- **It is active.** Not "pending" (invite not accepted) and not deactivated.

Put the host's email in your configuration (for example `ZOOM_HOST_EMAIL`). The API accepts an email wherever it asks for a `userId`.

### Plan matters

| Capability | Basic (free) | Pro and above |
|---|---|---|
| Create meetings through the API | Yes | Yes |
| Meetings longer than 40 minutes | No | Yes |
| Licensed users | No | Yes, one per paid seat |
| Add users to the account through the API | No (`No privilege`) | Yes |
| Alternative hosts | No (they must be licensed) | Yes, if they are licensed users in your account |

If you are on Basic now and plan to upgrade, build for Pro from the start. The same code works; the license and invite steps simply begin to succeed after the upgrade.

---

## 3. Create the Zoom app

You need to be the account **owner** or an **admin**, and your Zoom role must include the **Server-to-Server OAuth app** permission (**Admin → User Management → Roles**).

1. Go to the Zoom App Marketplace: **Develop → Build App → Server-to-Server OAuth**, and name the app.
2. **App Credentials.** Copy these three values into your backend's secret store, never into source code:
   - `ZOOM_ACCOUNT_ID`
   - `ZOOM_CLIENT_ID`
   - `ZOOM_CLIENT_SECRET`
3. **Information.** Fill in every required field: short description, company name, and developer name and email. Zoom will not activate the app while this page is incomplete.
4. **Feature.** Nothing is needed here for meetings. Open it and continue so it is marked done.
5. **Scopes.** Add the seven scopes below.
6. **Activation.** Click **Activate your app**. If you change the scopes later, come back and check the app is still active.

### The seven scopes

Use the **`:admin`** versions so the app can act on any user in your account, not just one.

| Scope | Lets the app |
|---|---|
| `meeting:write:meeting:admin` | Create a meeting for a user |
| `meeting:read:meeting:admin` | Read a meeting back (its host, join link, settings) |
| `meeting:update:meeting:admin` | Change a meeting's topic, time, agenda or alternative hosts |
| `meeting:delete:meeting:admin` | Delete a meeting |
| `user:read:user:admin` | Look up a user by email |
| `user:write:user:admin` | Add (invite) a user to your account |
| `user:update:user:admin` | Change a user's type, e.g. give them a license |

If you only ever use one fixed host and never touch other users, the four `meeting:*` scopes plus `user:read:user:admin` are enough. Add the other two only if your backend invites or licenses people.

### Configuration

```env
ZOOM_ACCOUNT_ID=
ZOOM_CLIENT_ID=
ZOOM_CLIENT_SECRET=
ZOOM_HOST_EMAIL=          # licensed user who hosts the meetings
ZOOM_TIMEZONE=America/New_York   # IANA name your meeting times are given in
```

Treat a missing value as "Zoom is off": skip Zoom work and log why, rather than failing whatever triggered it.

---

## 4. The API calls

Base URL: `https://api.zoom.us/v2`. Send `Authorization: Bearer <access_token>` and `Content-Type: application/json` on every call.

### 4.1 Get an access token

```http
POST https://zoom.us/oauth/token?grant_type=account_credentials&account_id={ZOOM_ACCOUNT_ID}
Authorization: Basic base64({ZOOM_CLIENT_ID}:{ZOOM_CLIENT_SECRET})
```

```json
{ "access_token": "eyJ...", "token_type": "bearer", "expires_in": 3600, "scope": "meeting:write:meeting:admin ..." }
```

- Cache the token until about a minute before `expires_in` runs out.
- On any `401` from the API, drop the cached token so the next call fetches a new one.
- Never log the token or the secret.

### 4.2 Look up a user

```http
GET /users/{email}
```

The response includes `id`, `type` and `status`:
- `type`: `1` = Basic, `2` = Licensed.
- `status`: `active`, `pending` (invite not accepted yet) or `inactive`.

A `404` with code `1001` means the user is not in your account.

### 4.3 Give a user a license (paid plans)

```http
PATCH /users/{userId}
{ "type": 2 }
```

This fails when every paid seat is already in use. Decide in advance whether your code should stop or carry on without that person. Never take a license from someone else automatically.

### 4.4 Invite a user who is not in your account (paid plans)

```http
POST /users
{
  "action": "create",
  "user_info": { "email": "person@example.com", "type": 2, "first_name": "Pat", "last_name": "Lee" }
}
```

- Zoom emails them an invite. Until they accept, their status is `pending` and they **cannot** host or be an alternative host.
- Code `1005` means they were already invited; treat that as success.
- On Basic this returns code `200`, "No privilege".

### 4.5 Create a one-time meeting

```http
POST /users/{hostEmailOrId}/meetings
{
  "topic": "Intro to Safety – 03/17/2027",
  "type": 2,
  "start_time": "2027-03-17T08:30:00",
  "duration": 480,
  "timezone": "America/New_York",
  "agenda": "Date: 03/17/2027\nTime: 8:30 AM – 4:30 PM (Eastern Time)",
  "settings": {
    "alternative_hosts": "pat@example.com,sam@example.com",
    "alternative_hosts_email_notification": true
  }
}
```

- `type: 2` is a **scheduled, one-time** meeting.
- `duration` is in minutes.
- The response gives `id` (the meeting id) and `join_url`. Store both.
- `join_url` usually embeds the passcode, so treat it like a shared secret: share it with attendees only.

### 4.6 Update a meeting

```http
PATCH /meetings/{meetingId}
{ ...any of the fields above... }
```

- The meeting id and join link stay the same, so links already sent out keep working.
- A `404` (code `3001`) means someone deleted the meeting directly in Zoom. Create a new one.

### 4.7 Read and delete

```http
GET    /meetings/{meetingId}     # includes host_id and join_url
DELETE /meetings/{meetingId}     # treat 404 / 3001 as already deleted
```

---

## 5. Things that catch people out

### Time zones
Zoom reads `start_time` in one of two ways:
- **with a `Z`** (`2027-03-17T13:30:00Z`): UTC; `timezone` only affects how Zoom displays it;
- **without a `Z`** (`2027-03-17T08:30:00`): local time in the `timezone` you send.

If your database stores local wall-clock times, send them **without** `Z`, together with the matching `timezone`. Mixing the two is the most common cause of meetings landing hours off.

### Alternative hosts
- They must be **licensed users in your own Zoom account**. Anyone else makes the request fail, or is left out.
- Check each person first, and only send those who are ready. Don't let one missing person stop the whole meeting being created.
- Zoom has no API for assigning a **co-host** before the meeting starts. Co-hosts are assigned live, during the meeting. An alternative host is the closest option: they can start the meeting and run it.

### Changing the host
A meeting can't be moved to a different host with a simple update. Delete it and create a new one under the new host. **The join link changes**, so resend it to attendees.

### Avoid duplicate meetings
- Create meetings from a background job, not inside a user-facing request: Zoom can be slow.
- Use a lock per record (a database row lock or a named lock) so a retry and a user action can't both create a meeting.
- Save the Zoom meeting id as soon as you have it.

### Skip calls that change nothing
Keep a fingerprint, such as a hash of the body you last sent, and skip `PATCH` when nothing changed. This saves API calls and rate-limit budget.

### Retries
- Retry on network errors, `429` and `5xx`, with backoff.
- Don't retry `4xx` errors that need a human, such as no free license or a deactivated user. Show them instead.
- A periodic job (for example every 10 minutes) can pick up meetings that are still waiting, such as an alternative host who has just accepted an invite.

### Rate limits
Zoom limits requests per second, and also caps how many meetings one user can create or update per day. Check the current numbers for your plan in Zoom's rate-limit docs. If you create many meetings under one shared host, spread the work out or split it across several hosts.

### History and auditing
Keep your own log of each create, update or delete: what changed (old → new), why, and who triggered it. Zoom's logs won't tell you which action in your app caused a change.

---

## 6. Troubleshooting

| What you see | Where | Meaning | Fix |
|---|---|---|---|
| `The app has been disabled by the developer` | token request (400) | The app is not active, or these credentials belong to a different (deactivated or deleted) app. | Complete Information and Feature, then deactivate and reactivate the app on Activation. Check the credentials match this app. |
| `Invalid client_id or client_secret` | token request | Wrong credentials, or the secret was regenerated. | Copy all three values again from App Credentials. |
| Code `124`, `Invalid access token` | any API call (401) | The token expired, or was issued before the app was reactivated or its scopes changed. | Drop the cached token and fetch a new one. |
| Code `4711`, "does not contain scopes" | any API call | A scope is missing for this endpoint. | Add the scope from section 3. Make sure it's the `:admin` version. |
| Code `1001`, `User does not exist` | `GET /users/{email}` | That email isn't a user in your account. | Invite them (paid plans), or add them in the Zoom admin portal. |
| Code `200`, `No privilege` | `POST /users`, `PATCH /users` | Your plan can't add or license users (Basic), or your admin role lacks the permission. | Upgrade the plan, or give your role the user-management permission. |
| License update fails | `PATCH /users/{id}` | Every paid seat is in use. | Free a seat or buy one. |
| Code `3001`, meeting not found | `GET/PATCH/DELETE /meetings/{id}` | The meeting was deleted in Zoom. | Create a new one, or treat it as deleted. |
| Meeting is hours off | Zoom calendar | `start_time` sent with a `Z` but meant as local time, or the wrong `timezone`. | See "Time zones" in section 5. |
| Meeting ends after 40 minutes | live meeting | The host is a Basic user. | License the host. |

---

## 7. Checklist

- [ ] Host user exists in your Zoom account, is active and licensed.
- [ ] Server-to-Server OAuth app created by an owner or admin.
- [ ] Information and Feature pages completed.
- [ ] The seven scopes added, all `:admin`.
- [ ] App activated, and checked again after any scope change.
- [ ] Account ID, Client ID, Client Secret and host email stored as secrets.
- [ ] Token cached, and refreshed on expiry or on a `401`.
- [ ] Times sent without `Z`, with the right `timezone`.
- [ ] Alternative hosts are licensed users in the same account.
- [ ] Meetings created in the background, with a per-record lock and retries.
- [ ] Your own history of what changed, why, and who triggered it.
