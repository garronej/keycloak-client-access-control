# keycloak-client-access-control

Restrict application access in Keycloak using client roles, with federated login, silent SSO checks, and localized denial messages.

Configuration recipe for [InseeFrLab/onyxia#1074](https://github.com/InseeFrLab/onyxia/issues/1074).

A user may have a valid account at the upstream identity provider and a valid Keycloak SSO session without being approved to use Onyxia. Require the **client role `onyxia.user`** before Keycloak completes an authorization request for Onyxia. An administrator grants that role when access is approved.

The recipe assumes one enabled upstream IdP used by default. It covers both fresh brokered login and reuse of an existing realm session. The denial page is served by Keycloak; this does not add a banner or a pending-approval page inside Onyxia itself.

The playground was tested on Keycloak **26.8.2**. GitHub is its upstream IdP, but the role checks work after an OIDC or SAML broker login as well. In the instructions below, substitute the alias of your existing provider wherever `github` appears. The authentication-flow names containing `github` are just names and may be renamed consistently.

## Files

| File | Purpose |
| --- | --- |
| `demo-realm-onyxia-export.json` | Filtered, sanitized configuration exported from the working `demo-realm`. It retains the existing custom Remember Me authenticator. |
| `onyxia-playground-realm.json` | Portable reproduction for a new realm on stock Keycloak. Prefer this file for an isolated reproduction. |
| `export-notes.json` | Records what was retained, removed, and adjusted, including the source export checksum. |
| `validation.json` | Import and authorization checks performed against an isolated stock Keycloak instance. |

Both JSON configurations list exactly two application clients: `onyxia` and `onyxia-api`. They retain the scopes, flow dependencies, role, IdP configuration, and translations those clients need. They contain no users, user grants, groups, signing keys, SMTP configuration, custom theme references, or unrelated application clients. New realms still acquire Keycloak's built-in account and administration clients automatically.

The IdP client ID and secret are environment placeholders, `${UPSTREAM_IDP_CLIENT_ID}` and `${UPSTREAM_IDP_CLIENT_SECRET}`. The API client secret is omitted. No working credentials are included.

The portable file differs from the filtered live snapshot in these documented ways:

- The realm is named `onyxia-playground`.
- The optional custom `remember-me-authenticator` is replaced by stock **Allow access**. The admission mechanism needs no extension; see the optional Remember Me note below.
- `onyxia-api` is resource-only (`bearerOnly: true`), with interactive and direct grants disabled. The live snapshot retains the playground's confidential-client settings.
- The English text uses “You do not” to avoid straight-apostrophe processing by MessageFormat.
- Local self-registration and password reset are disabled in this isolated reproduction.

No live realm settings were changed while producing these files.

## 1. Register the application clients

If the clients already exist, update them in place. Do not replace working clients or their existing roles.

### `onyxia`: the browser application

Under **Clients → Create client**, create an OpenID Connect client with client ID `onyxia`.

| Setting | Value |
| --- | --- |
| Client authentication | Off: this is a public SPA client |
| Standard flow | On |
| PKCE method | `S256` |
| Implicit flow | Off |
| Direct access grants | Off |
| Service accounts | Off |
| Valid redirect URIs | The application's actual return URL(s) |
| Web origins | The application's actual origin(s) |

The exported playground permits `http://app.localhost:3000/`. Adapt these to your installation; a production application should register the exact return URL it uses when possible.

Turning off direct access grants prevents a username/password token request from bypassing the browser and broker flows described below. Keep other grant types disabled unless separately configured for the same admission policy.

### `onyxia-api`: the resource/audience identifier

Create or reuse an OpenID Connect client named `onyxia-api` to identify the protected API. For offline JWT validation it does not need to be an interactive login application or to have a client secret used by the SPA.

On the `onyxia` client's dedicated scope, add an **Audience** mapper:

| Setting | Value |
| --- | --- |
| Name | `onyxia-api-audience` |
| Mapper type | Audience (`oidc-audience-mapper`) |
| Included client audience | `onyxia-api` |
| Add to access token | On |
| Add to ID token | Off |

Its relevant exported configuration is:

```json
{
  "included.client.audience": "onyxia-api",
  "access.token.claim": "true",
  "id.token.claim": "false"
}
```

The API must validate access tokens and expect the `onyxia-api` audience. The frontend client ID is `onyxia`. For [the TanStack Router playground](https://www-preview.oidc-spa.dev/examples/tanstack-router?source=.env), these settings are:

```dotenv
VITE_KEYCLOAK_CLIENT_ID=onyxia
KEYCLOAK_EXPECTED_ACCESS_TOKEN_AUDIENCE=onyxia-api
```

Restart the development server after editing its `.env` file.

## 2. Create the approval role

Open **Clients → onyxia → Roles → Create role** and create a role named exactly `user`.

This is a **client role on `onyxia`**, not a realm role. Its reference inside authentication conditions is `onyxia.user`.

Do not make it a default role, automatically assign it to every brokered user, or attach it to a default group. That would approve everyone at their first login.

To approve someone later, use **Users → the user → Role mapping → Assign role → Filter by clients**, then select `onyxia / user`. Alternatively, map this client role to a dedicated approval group and manage group membership. The condition also recognizes effective roles inherited through groups or composites.

## 3. Add a client scope that identifies Onyxia requests

The provider's Post login flow is shared by every application that uses that IdP. Its restriction must therefore distinguish Onyxia requests from other clients' requests.

Create an OpenID Connect client scope named **`onyxia-access`**:

- It needs no protocol mapper.
- Set **Include in token scope** to Off; the name is just a flow marker.
- Attach it as a **Default** client scope to `onyxia` only.
- Do not add it to the realm's default client scopes or attach it to other applications.

A Default attachment matters: Onyxia cannot opt out by omitting the scope name from its authorization request. A condition checks the client's configured default scope even when its name is absent from the token's `scope` claim.

## 4. Configure the browser flow for existing realm sessions

Under **Authentication → Flows**, duplicate `browser` as **`onyxia-browser-github-role`**. Keep the realm's Browser binding unchanged.

Configure the copy as follows, in this order:

```text
onyxia-browser-github-role
├─ onyxia-existing-session                         ALTERNATIVE
│  ├─ Cookie                                      REQUIRED
│  └─ onyxia-session-reject-missing-role           CONDITIONAL
│     ├─ Condition - user role                    REQUIRED
│     └─ Deny access                              REQUIRED
└─ Identity Provider Redirector                   ALTERNATIVE
```

To build that structure from the duplicate:

1. Disable the copy's original top-level **Cookie**, **Kerberos**, and **Forms** executions. Disable or remove them only in this copied flow. The export removes those disabled branches to make it easier to read.
2. Add a subflow named `onyxia-existing-session`, set it to **Alternative**, and move it before Identity Provider Redirector.
3. Inside it, add **Cookie**, set to **Required**.
4. After Cookie, add `onyxia-session-reject-missing-role`, set to **Conditional**.
5. Inside the conditional subflow, add **Condition - user role**, set to **Required**. Configure **User role = `onyxia.user`**, **Negate output = On**.
6. After the condition, add **Deny access**, set to **Required**. Configure **Error message = `onyxia-access-denied`**. Enter the key itself, not `${onyxia-access-denied}`.
7. Leave the top-level **Identity Provider Redirector** set to **Alternative** and configure **Default Identity Provider = the existing IdP alias** (`github` in the export).

The relevant condition configuration is:

```json
{"condUserRole": "onyxia.user", "negate": "true"}
```

The relevant denial configuration is:

```json
{"denyErrorMessage": "onyxia-access-denied"}
```

With a valid realm cookie, Keycloak identifies the user and then checks their role. Without a usable cookie, it proceeds to the upstream IdP. There is no enabled local username/password form in this client's flow.

Do not put the only role check inside Forms: Cookie login can skip Forms. Also, do not add a Required denial subflow beside Alternative Cookie/Redirector executions at the same level. Keep the Alternative choice at the outer level and the Required/Conditional sequence inside its branch.

Bind the copy under **Clients → onyxia → Advanced → Authentication flow overrides → Browser flow**. Depending on the console version, the override controls may appear in a different section of the client settings. Set the override on **`onyxia` only**. Do not change **Authentication → Bindings → Browser flow** for the realm.

The built-in Cookie and alternative-flow behavior is described in the [Keycloak authentication-flow documentation](https://www.keycloak.org/docs/latest/server_admin/index.html#_authentication-flows).

## 5. Configure the post-broker flow for fresh IdP logins

The browser override alone does not cover the return from an external identity provider. Add the role restriction to the provider's **Post login flow** as well. A **First login flow** alone is insufficient because it does not run on every subsequent brokered login.

If the provider already has a post-login flow, duplicate it and preserve its existing required steps. The live playground copied `post-broker-remember-me`. If there is no existing flow, create a Basic top-level flow and add a Required **Allow access** at the top so requests for other clients can complete successfully too.

The portable exported version has this structure:

```text
onyxia-github-post-login
├─ Allow access                                   REQUIRED
└─ onyxia-post-login-only                         CONDITIONAL
   ├─ Condition - client scope                    REQUIRED
   ├─ onyxia-post-reject-missing-role              CONDITIONAL
   │  ├─ Condition - user role                    REQUIRED
   │  └─ Deny access                              REQUIRED
   └─ Allow access                                REQUIRED
```

Configure the outer **Condition - client scope** as:

```json
{"client_scope": "onyxia-access", "negate": "false"}
```

Configure the inner user-role condition and Deny access exactly as in step 4:

- User role: `onyxia.user`.
- Negate output: On.
- Denial message key: `onyxia-access-denied`.

**Keep the final Required Allow access inside `onyxia-post-login-only`, after the conditional denial.** When the user has the role, the inner denial subflow is skipped; Allow access gives the enclosing subflow a successful execution. Without it, approved users can receive the misleading “Invalid username or password” error after the upstream login. This was reproduced and corrected in the playground.

Allow access is sequential, not an alternative to Deny access. A user without the role is denied before that success step is reached.

Open **Identity providers → the default provider → Post login flow** and select `onyxia-github-post-login`. Preserve its First login flow and existing linking rules. Other applications skip the Onyxia-only conditional because they do not have `onyxia-access` attached.

The post-login binding is a standard broker hook; see [Keycloak's Post login flow documentation](https://www.keycloak.org/docs/latest/server_admin/index.html#_post_login_flow).

This removes the Keycloak username/password/IdP-choice screen for normal fresh Onyxia login. Existing required actions, first-login profile review, account-linking checks, and upstream consent screens may still require interaction; those are separate policies and should be assessed independently.

### Optional: remember the session after the browser is closed

We also use the optional [Herdo Remember Me authenticator](https://github.com/Herdo/keycloak-remember-me-authenticator). It marks brokered logins as “Remember Me” without requiring the user to select a checkbox on a Keycloak login form. This is especially useful when Keycloak acts as a bridge to a single default IdP and users never see that form: the remembered Keycloak session can survive closing and reopening the browser, avoiding another login round-trip while the session remains valid.

To use it, install a build compatible with your Keycloak version, enable **Realm settings → Login → Remember me**, and put **Remember Me Authenticator** (`remember-me-authenticator`) as a **Required** step at the start of the IdP's post-login flow, before the Onyxia-only conditional. It can replace the **first, top-level Allow access** in the portable flow above. Keep the **final Allow access inside `onyxia-post-login-only`**, which is still needed for approved users.

Configure the desired **SSO Session Idle Remember Me** and **SSO Session Max Remember Me** under Realm settings → Sessions; the session still expires according to those policies. See [Keycloak's session timeout settings](https://www.keycloak.org/docs/latest/server_admin/index.html#_timeouts). The filtered live export already includes this plugin step; the portable export omits the dependency. The role check still runs when an existing remembered session is used to request Onyxia tokens.

## 6. Add the English and French denial messages

Under **Realm settings → Localization**:

1. Enable Internationalization if needed and add English (`en`) and French (`fr`), preserving other enabled locales.
2. Under **Realm overrides**, select English and add key `onyxia-access-denied` with:

   > You do not have access to Onyxia yet. Please contact your administrator at admin@my-organization.eu.

3. Select French and add the same key with:

   > Vous n’avez pas encore accès à Onyxia. Veuillez contacter votre administrateur à l’adresse admin@my-organization.eu.

These are new, dedicated message keys; they do not replace the realm's generic access-denied message for other applications. A theme can also provide the same keys in `messages_en.properties` and `messages_fr.properties` instead of using realm overrides.

Use the standard `ui_locales=en` or `ui_locales=fr` authorization parameter to test the selection. The example app currently supplies `ui_locales=en`; its initial language therefore stays English unless that parameter is changed. The error page's language selector can also be used.

## 7. Validate both successful and rejected logins

Test each row with a new authorization request. Do not rely solely on an application tab that already holds an access token.

| Scenario | Expected result |
| --- | --- |
| No local realm session; IdP user lacks `onyxia.user` | Upstream login occurs; Keycloak then displays the contact-admin denial; no Onyxia authorization code is issued. |
| Same path with `onyxia.user` | Login completes; token exchange succeeds; protected resources load. |
| Active realm session; no `onyxia.user`; ordinary login | Denial page appears without asking for the local password. |
| Active realm session; no `onyxia.user`; `prompt=none` | Redirect to the registered callback with an OIDC error and no authorization code. In the tested built-in denial path, the error is `login_required`. |
| Active realm session and `onyxia.user`; `prompt=none` | Authorization code is returned without interactive authentication. |
| Same realm user opens another client without `onyxia-access` | That application keeps its existing authentication behavior. |
| Request `ui_locales=fr` | The French denial and contact email render. |
| Access token is missing | The API rejects the request. |

For successful requests, inspect the access-token claims: `aud` must contain `onyxia-api`; `resource_access.onyxia.roles` should contain `user` when the standard roles mapper is enabled. Creating an audience mapper and creating a role are separate operations.

The portable export was imported into a disposable stock Keycloak 26.8.2 instance. Existing-session rejection, both denial translations, approval, PKCE token exchange, audience/role claims, rejection after role removal on the next authorization request, and isolation from a separate client were checked there. The real GitHub credentials are intentionally absent, so a real upstream GitHub round-trip was not rerun in that container. The live playground's GitHub login and authenticated todo API were verified separately after adding the final Allow access step. See `validation.json` for the precise checks.

## 8. Reproduce from the portable export

Use **`onyxia-playground-realm.json`** for a new isolated realm. Configure a separate development application at the upstream IdP. For GitHub, its callback is:

```text
http://localhost:8080/realms/onyxia-playground/broker/github/endpoint
```

Set these environment variables in your own shell before starting the container:

```sh
export UPSTREAM_IDP_CLIENT_ID='your-development-IdP-client-id'
export UPSTREAM_IDP_CLIENT_SECRET='your-development-IdP-client-secret'
export KC_BOOTSTRAP_ADMIN_PASSWORD='choose-a-local-development-admin-password'
```

From the directory containing the JSON file:

```sh
docker run --rm --name onyxia-approval-playground \
  -p 127.0.0.1:8080:8080 \
  -e KC_BOOTSTRAP_ADMIN_USERNAME=admin \
  -e KC_BOOTSTRAP_ADMIN_PASSWORD \
  -e UPSTREAM_IDP_CLIENT_ID \
  -e UPSTREAM_IDP_CLIENT_SECRET \
  -v "$PWD/onyxia-playground-realm.json:/opt/keycloak/data/import/onyxia-playground-realm.json:ro" \
  quay.io/keycloak/keycloak:26.8.2 \
  start-dev --import-realm --hostname http://localhost:8080
```

Point the playground app at `http://localhost:8080/realms/onyxia-playground`, keep client ID `onyxia` and API audience `onyxia-api`, and restart it. Sign in once through the IdP, then assign `onyxia.user` to the resulting local Keycloak user when you want to test approval. User grants are deliberately absent from the exported files.

For an existing production realm, follow the manual client/flow configuration steps instead of overwriting it with this reproduction. The Admin Console's **Partial import** is not a way to install the custom authentication flows and their bindings: its resource handlers do not import those flow definitions. Use a full new-realm import/startup import for the reproduction, or create/configure the flows in the console/Admin API for an existing realm.

Admin Console exports mask secrets and are configuration references, not complete backups. This package was filtered further, and the portable file was separately import-tested. See the [official import/export guide](https://www.keycloak.org/server/importExport) and [container guide](https://www.keycloak.org/server/containers).

## Scope of the protection

This policy gates **new browser authorization requests**, including silent SSO using an existing realm session. It prevents an unapproved user from completing those requests for Onyxia.

It does not rerun the browser flow for an already issued access token or an existing refresh-token grant. Revoking the role therefore blocks the next authorization request but does not, by itself, invalidate every previously issued token. Immediate ongoing revocation requires a deliberate token/session and API-authorization policy. Keep normal backend token validation in place.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| Approved users see “Invalid username or password” after the IdP login | The Onyxia-only post-login subflow must end with Required Allow access after the conditional denial. |
| Existing realm SSO bypasses approval | The original standalone Cookie execution must be disabled in the Onyxia copy; use Cookie followed by the role check in the same branch. |
| Fresh IdP login bypasses approval | Verify the provider's actual Post login flow binding and that `onyxia-access` is attached to Onyxia as Default. |
| Every application is restricted | The marker scope was made realm-default/attached elsewhere, or the shared post-login role condition was not guarded by the client-scope condition. |
| Everyone is approved on first login | Look for a default role, default-group role, or hardcoded IdP role mapper granting `onyxia.user` automatically. |
| The page displays `onyxia-access-denied` literally | Check the selected locale's override, the exact message key, and the active login theme's message handling. |
| An English apostrophe disappears | Use “do not”, a typographic apostrophe, or MessageFormat-compatible escaping. |
| The role is present but the API rejects the token | Check `aud`, the audience mapper, issuer, expiration, and API validation settings. |
| A stock Keycloak import references an unknown Remember Me authenticator | Use the portable file, or install the optional plugin described above; the filtered live snapshot retains that extension. |
