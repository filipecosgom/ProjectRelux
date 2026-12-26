# Known issues

Issues found on 2026-12-26 while running the app locally (WildFly 35, backend at commit `9f75494`). Each entry says what happens, how to reproduce it, and where the cause is or probably is. Entries marked **cause confirmed** were traced to the exact code. Entries marked **cause not confirmed** list the code to look at first.

Backend unit tests (`mvn test` in `backend/`) all pass: 38 tests in `CategoryBeanTest`, `ProductBeanTest` and `UserBeanTest`. None of them cover the issues below.

## 1. Admin statistics dashboard is empty

**Symptom:** on `/admin`, the "Dashboard de Estatísticas" shows no numbers and no charts. Six of the seven `/admin/stats/*` endpoints return HTTP 500. The seventh returns data the frontend does not read.

**Reproduce:** log in as an admin, open `/admin`, or call the endpoints directly:

```bash
curl http://localhost:8080/filipe-proj5/rest/admin/stats/products
```

| Endpoint | Result | Cause (confirmed) |
|---|---|---|
| `/stats/users` | 200, but the UI shows blanks | The backend returns `totalUsers` and `verifiedUsers` (`AdminService.getUserStats`). The frontend reads `userStats.total` and `userStats.verified` (`frontend-react/src/pages/AdminPanel.js`, around line 1051). |
| `/stats/products` | 500 `EstadosDoProduto cannot be cast to String` | `ProductDao.countProductsByState()` casts `r[0]` to `String`. `state` is an `EstadosDoProduto` enum (`@Enumerated(EnumType.STRING)`). |
| `/stats/categories` | 500 `Missing constructor for type 'CategoryDto'` | `CategoryDao.getCategoriesByProductCount()` uses `new CategoryDto(c.name, COUNT(p))`. `CategoryDto` only has `()` and `(int id, String name)`. |
| `/stats/products-by-user` | 500 | `UserDao.getProductsByUser()` compares `p.state` with lowercase strings (`'rascunho'`, `'publicado'`, …). The enum values are uppercase, and `PUBLICADO` does not exist (the enum has `DISPONIVEL`). |
| `/stats/average-time-to-purchase` | 500 `extract() … argument is of type Duration` | `ProductDao.calculateAverageTimeToPurchase()` runs `EXTRACT(DAY FROM (purchaseDate - publicationDate))`. In Hibernate 6 that subtraction gives a `Duration`, not a temporal value. It also filters on `'comprado'` (lowercase). |
| `/stats/registered-users-over-time` | 500 `Could not resolve attribute 'registrationDate'` | `UserDao.getRegisteredUsersOverTime()` uses `u.registrationDate`, but `UserEntity` has no such field. |
| `/stats/purchased-products-over-time` | 500 `Missing constructor for type 'TimeSeriesDto'` | `TimeSeriesDto` has `(String date, long count)`, but the query passes a `java.sql.Date`/`LocalDate`. It also filters on `'comprado'`. |

**Related gaps to fix at the same time:**
- `ProductEntity.publicationDate` and `purchaseDate` are never set anywhere. Even after the queries are fixed, the time-based statistics stay empty until products record those dates on creation and purchase.
- `UserEntity` needs a registration date for the registrations-over-time chart.
- None of the `/admin/stats/*` endpoints check that the caller is an admin. They do not even require a token.

## 2. Sent chat messages appear twice

**Symptom:** in `/chat/:username`, every message the logged-in user sends shows up twice: once with a `pt-PT` timestamp (`26/12/2026, 04:31:20`) and once with a raw ISO timestamp (`2026-12-26T04:31:20.728571`). After a page reload, the history shows each message once.

**Reproduce:** log in as two users in two browsers, open a chat between them and send a message.

**Cause (not confirmed):**
- `Chat.js` `handleSendMessage` (around line 175) appends the sent message to local state right after the `POST /messages`.
- The second copy, with the ISO timestamp from `LocalDateTime.toString()`, arrives over the chat WebSocket. Two places can produce it:
  - the second `webSocketService.onMessage` handler in `Chat.js` (around line 97), which appends any message where `message.recipient === recipient`;
  - `ChatMessageController`, which pushes message JSON back to the sender's session (`ChatWebSocket.sessions.get(message.getSender())`).
- `Chat.js` also registers two `onMessage` handlers, and React `StrictMode` (`index.js`) mounts effects twice in development, so check that only one handler is active.

**Also note:** `ChatWebSocket.onMessage` has `chatMessageDao.persist(...)` commented out. Messages sent over the WebSocket alone are not stored. Only the REST `POST /messages` call saves them.

## 3. `PUT` requests corrupt accented characters

**Symptom:** updating a product with `PUT /products/{id}` saves accented characters as `�`. For example, "Vestido de verão" is stored as "Vestido de ver�o". The same text sent with `POST /products/add` is stored correctly.

**Reproduce:**

```bash
curl -X PUT http://localhost:8080/filipe-proj5/rest/products/1 \
  -H "Authorization: <token>" -H "Content-Type: application/json" \
  --data '{"title":"Vestido de verão", ...}'
```

Sending the JSON with only ASCII bytes (`"ver\u00e3o"`) is stored correctly, so the server is decoding the request body with the wrong charset.

**Cause (not confirmed):** both methods declare `@Consumes(MediaType.APPLICATION_JSON)`. Nothing in the backend sets the request character encoding (there is no `setCharacterEncoding` and no charset in `@Consumes`). Check whether the frontend edit form shows the same problem, then set UTF-8 explicitly, for example with a servlet filter that calls `request.setCharacterEncoding("UTF-8")`, or `@Consumes("application/json; charset=UTF-8")`.

## 4. Login logs the user out at once if the `session_timeout` setting is missing

**Symptom:** right after logging in, the browser shows "Sessão expirada. Você será desconectado." and goes back to `/login`.

**Cause (confirmed):**
- `SettingsDao.updateSetting` only updates an existing row and never creates one. On a fresh database the `settings` table is empty, so `PUT /admin/settings/session-timeout` fails with "Erro ao atualizar o tempo de expiração".
- `GET /admin/settings/session-timeout` then returns `{"timeout": null}`. `SessionManager.js` sets the timeout to `null`, which becomes a 0 ms timer and logs the user out.
- (`SessionFilter` on the backend falls back to 30 minutes, so only the frontend is affected.)

**Workaround:** insert the row by hand. The README setup steps include this:

```sql
INSERT INTO settings (key, value) VALUES ('session_timeout', '30');
```

**Fix ideas:** create the row on startup or in `updateSetting` when it is missing, and in `SessionManager.js` ignore a null or invalid timeout.

**Related:** `SessionFilter` does not really expire sessions. `getLastAccessFromToken` always returns `LocalDateTime.now()`, and `updateLastAccess` is empty.

## 5. Smaller issues

- **Compiler target:** `backend/pom.xml` sets `maven.compiler.source` and `target` to `8`, while the README says Java 21.
- **Duplicate libraries in the WAR:** `hibernate-core` and the PostgreSQL driver are packaged inside the WAR (not `provided`), alongside WildFly's own Hibernate.
- **`persistence.xml`** lists only `UserEntity`, `CategoryEntity` and `ProductEntity`. `ChatMessageEntity`, `NotificationEntity` and `SettingsEntity` are still picked up because WildFly scans the archive. Listing them, or setting `exclude-unlisted-classes` explicitly, would make that explicit.
- **No email sending:** account verification and password recovery only print the link to the server log (`UserBean.registerUser`, `UserBean.recoverPassword`). Nothing sends an email.
- **`frontend-react/README.md`** is still the Create React App template.
