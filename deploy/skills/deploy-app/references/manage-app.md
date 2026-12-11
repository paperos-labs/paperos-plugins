# Manage an Existing App

Read this for code updates, post-deploy SSO, env, DNS, or lifecycle requests. Do not call
`create_app_deployment` for routine configuration changes. It creates a new container.

For PaperOS integration registration, setup/status, linked accounts, or tokens, use the
`paperos-api-integration` skill. Its `owner_org_id` is the owning PaperOS
workspace, separate from this deployment's `app_name` or `run_id`. An app can
register while hosted elsewhere or using its own login; registration does not
require enabling this deployment's SSO gate.

## Identify the Target

SSO and env tools take `app_name` and operate on the authenticated user's app of
that name, or on the one shared app of that name they are a member of; live
pushes target that app's latest active deployment. Lifecycle, status, and logs
take `run_id`. Reuse IDs from tool results or the user's identified dashboard
deployment. Resolve ambiguous targets before mutation; do not guess run IDs or
use a deployment the user cannot already access.

The dashboard is at the connected server's `/dashboard/`, currently
`https://deploy.onpaper.co/dashboard/`. It lists deployments and exposes actions
not available as MCP tools. Do not invent tools or harvest browser tokens to
access its authenticated API.

The optional **Partner integrations** page at `/dashboard/integrations.html`
covers registration, credential recovery, setup requests/status, and optional
linked-user JSON export. It uses the developer's PaperOS workspace
for registration and the selected app's credentials for subsequent steps, not a
deployment ID. Show/Hide credentials affects only the credential fields; setup
and linked users remain usable and keep their state. Setup status is read when
apps load; refresh it manually for later updates. Admin setup remains manual.
Linked users support search by name, email, ID, or workspace, 25 users per page,
and expandable details. Export JSON includes all loaded users, regardless of
the search or current page. Agents use the tools in the `paperos-api-integration`
skill without opening the dashboard.

## Redeploy Code

```python
redeploy_app(run_id="1778174516-weather")
```

To change the deployment's branch when requested:

```python
redeploy_app(run_id="1778174516-weather", branch="release/v2")
```

For deployments created with a v5+ agent and a saved deployment recipe. Existing
containers are not upgraded. The container must already be running; redeploy
does not boot it or create a replacement. Use only tools the connected server advertises.

The server creates a **new run ID**, linked to the same container, then runs
`check-agent`, `pull-code`, `build-app`, `restart-app`, and `smoke-test`. Poll the
returned ID every 5-10 seconds and report step changes without asking the user
to check. Read failed-step logs. On success return the exact `live_url` and any
`custom_domain`; a URL in the initial acknowledgment is not proof of completion.

Without `branch`, the server keeps the saved branch; older runs without branch
metadata keep the checkout's tracked branch. An explicit branch requires a v7+
agent advertising `branch-selection`; unsupported agents fail before pulling.
Git fetches the exact remote branch, switches without discarding local changes,
and fast-forwards only. Missing branches and tag-only names fail without fallback.
The actual checkout branch is saved, including after a successful switch followed
by a failed build; a refused switch keeps the previous branch. The dashboard's
Redeploy button retains this saved branch. The authenticated REST equivalent is
`POST /api/deployments/{run_id}/redeploy` with `{"branch":"release/v2"}`; an empty
body or `{}` keeps the saved branch. Install/build uses the original
server-rendered recipe and the current on-container `.env`, including build-time
frontend values. Only the app service restarts, not the container. Env, SSO gate,
DNS and app data are preserved.

Before each redeploy, the server checks login-email-domain/org approval, the
dashboard-linked GitHub identity's current repository read access, and the App's
repository selection. Missing identity linking returns `github_connection_required`
with no run ID: ask the user to Connect GitHub in the dashboard, then retry. Never
send a GitHub authorization URL through the agent or poll a denied call.

PaperOS keeps its existing GitHub credential;
partner deployments obtain a fresh read-only GitHub App token for each pull and
remove/revoke it afterward. Never supply credentials in the redeploy request.

This is an in-place update: downtime is possible and there is no automatic
rollback. A failed build or health check can leave the checkout updated; do not
claim the previous version is still serving. Report the actual failure before
retrying. Do not erase local changes, silently swap templates, disable SSO, or
create another container as automatic recovery. Legacy deployments require an
explicitly authorized replacement, not an automatic image or agent upgrade.

## SSO Gate

```python
set_app_sso_gate(app_name="weather", enabled=True)
```

Enabling reuses saved credentials for the same deployment, issuer, and callback
or registers a new OAuth client, then pushes a Caddy/oauth2-proxy gate to the
latest live container. Success returns `enabled=True`, `client_id`, and `url`.
Use that returned URL. Backend, frontend, and fullstack apps are supported when
the necessary serving config exists. An older frontend/fullstack deployment
without a captured serving block needs a replacement deployment; explain that before
creating a replacement container.

The wrapper authenticates visitors with PaperOS without modifying app code.
It gates static files and APIs as well as pages; it does not configure a per-app
membership allowlist or anonymous webhook bypass. A successful toggle reports applied
configuration, not a completed user login.

Behind the gate, browser-authenticated requests carry `X-Auth-Request-User`,
`X-Auth-Request-Email`, and the user's **OAuth access token** in
`X-Auth-Request-Access-Token`; client-sent `X-Auth-Request-*` headers are
stripped. Gates enabled before this forwarding shipped do not send the token
until `set_app_sso_gate(app_name, enabled=True)` is applied once more. Legacy
gates without saved credentials get a new client and cookie secret on that
first update; users may need to sign in again. Only do that when the app needs the token,
e.g. to call the PaperOS Developer API (see the `paperos-api-integration` skill).

This token identifies the user; SSO does not choose a PaperOS workspace or
integrate the app's code. The backend sends it as Bearer to the selected
workspace's API URL. PaperOS checks membership and scopes the request internally,
then returns the requested data. No OAuth-to-ID-token conversion is needed.
Keep tokens backend-only; do not echo headers to browser JavaScript. Current
gates strip credential headers from public OAuth endpoint responses, but the
app must also avoid exposing them in its own responses or logs.

```python
set_app_sso_gate(app_name="weather", enabled=False)
```

Disabling removes the gate and makes the app public. Only do this when that
access change is intended by the user, never just to pass a test. It returns
`enabled=False` and retains saved credentials for the next enable. With no live
container it can merely mark stored state disabled; do not
claim to have tested an app that is down.

There is no MCP `get_app_sso` tool. `get_deployment_run_status` shows the original run's
steps, not the current gate after later toggles. Do not repeatedly enable SSO to
poll: each enable applies configuration and restarts the gate. The dashboard reads stored state
and polls a live `gate-status` probe (`gated`, `open`, `down`) through transient
restarts. That probe still does not exercise the full login flow.

Matching saved configurations reuse the client and cookie secret while applying
the current gate configuration. A changed deployment, issuer, or callback needs
new credentials. Older gates acquire reusable credentials on their next explicit
enable; existing gates are not automatically updated. A failed agent apply can
retry the saved registration, but success still requires the gate to be applied.

Stored SSO state is not automatically applied to a fresh deployment; use
`sso=True` for new protected deployments. OAuth clients are not currently
deregistered on disable/destroy. Do not promise complete client cleanup or
blindly retry registration after an uncertain response.

## App API keys for jobs and imports

The deployment owner or a member can create multiple named **App API keys** on its dashboard
detail page after enabling SSO. Name each for its caller, such as "Nightly imports"
or "Export service". Each secret is shown once; store it in the calling job's
secret store. The eye button only shows/hides the current one-time secret. Done
clears it without revocation; the key's name, creation date and Active status
remain visible after Done or reload. Lost secrets cannot be retrieved: revoke
that key and create a replacement. Send `Authorization: Bearer <key>` over HTTPS, not
in a URL. There is no MCP key-management tool. Never ask for the key in chat or
put it in frontend code, Git, logs, or a deployment-token field.

The key admits all app endpoints and HTTP methods through the gate, without
endpoint scopes or automatic expiry. It does not grant access to another app,
the MCP server, redeploy endpoints, or PaperOS data. No user identity or OAuth
token is supplied to the app; its own authorization still applies. In particular,
it cannot replace a user's token for the PaperOS Developer API. The separate
GitHub Actions token authorizes redeployment, not requests to the app.

Revoke a specific key from the same dashboard; this immediately blocks subsequent
checks for that key, without affecting other keys or browser sign-in. Redeploys
keep the keys, while destroying the deployment invalidates them. Replacement
deployments need their own keys. Disabling SSO makes the app public; it retains
the keys for re-enable rather than revoking them.
Creating a key reapplies the gate using existing saved credentials; legacy
gates without saved credentials may require visitors to sign in again.

An invalid/revoked app key returns 401. A verification outage returns 503 or
proxy 502, not access or a browser redirect. Machine verification depends on
deploy-mcp; browser SSO does not. Retry read-only calls as appropriate, but do
not blindly retry an import/write after a timeout with an unknown outcome.

## Custom DNS

During deployment use `custom_subdomain`; afterward use
`set_app_domain(run_id, subdomain)` or the dashboard's custom domain action.
The authenticated REST equivalent is `POST /api/deployments/{run_id}/custom-domain`
with `{"subdomain":"weather"}`. The run must belong to the caller; its latest
container state is used even when the caller supplies an older run ID.

Only `<prefix>.onpaper.co` is supported. Prefixes are 2-32 lowercase
alphanumeric/hyphen characters, starting and ending with an alphanumeric.
An existing record is a conflict, not permission to replace it. Do not advertise
arbitrary bring-your-own-domain support or automatically choose another name.
The deploy's `live_url` remains canonical; `custom_domain` is the alias.

SSO registers its callback against the custom domain if present. Both domain
interfaces automatically refresh an enabled gate; other hostnames redirect
to that callback host before login so cookies stay on the same hostname.
If DNS saves but SSO refresh fails, the API returns HTTP 502 with the saved
`custom_domain`, `url`, and an error; the MCP error includes the same saved result.
Retry `set_app_domain` with that same subdomain or save it in the dashboard;
it skips DNS creation and retries SSO. Never disable SSO to recover.

On explicit user request, `release_app_domain(run_id)` (or REST `DELETE` on the
same route) switches enabled SSO to the original `tls-*` address before deleting
DNS. It does not stop the app or disable SSO. A failed SSO switch leaves DNS alone;
a DNS deletion error is reported, not treated as success. A successful release
clears `custom_domain` across the container's runs and returns the original `url`.
`released_domain` remembers the old name for the dashboard, not ownership or a
reservation. Later container destruction must not delete that released name.

Re-enable with `set_app_domain` using the previous prefix, or another name chosen
by the user. A name taken by another deployment is a conflict; do not overwrite
it or choose a replacement name without the user's direction.

## SSO Hostname Whitelist Warning

PaperOS SSO hostname/brand registration is separate from DNS and OAuth client
registration. The sign-in page can show this exact example:

> The domain distribution-slice.onpaper.co is not registered, so you'll be redirected to staging.paperos.dev. If you think this is in error, please reach out to support@paperos.com.

Ask PaperOS to whitelist the exact custom hostname in the SSO brand registry.
DNS creation, OAuth client registration, and releasing/reclaiming DNS do not
manage that registry. Do not disable SSO, redeploy the app, or repeatedly toggle
SSO. After registration, start a fresh login from the app URL, not a saved
callback URL. Gate installation or a healthy app does not prove sign-in works.

Server-side diagnosis: the sign-in frontend checks `/api/public/brand` with
`brand_domain=<hostname>` against the SSO API. A missing entry returns 404; a
network/server error can also trigger the frontend's fallback, so verify the
response before assuming the entry is missing. That fallback rewrites the
callback to the default brand hostname. A generic 403 is not this diagnosis:
oauth2-proxy's missing-CSRF-cookie error requires checking that login and callback
use the same hostname and retrying a fresh flow. Never copy tokens, cookies, or
authorization codes into reports. Existing gates gain canonical-host redirects
when reapplied or when their domain is saved. Reapplying is a mutation, even
when credentials are reused; it is not proof of a completed login.

## Persistent Environment Variables

```python
get_stored_app_env(app_name="weather")
```

Returns `env_vars` and `updated_at`; values may be secrets. Read only what the
requested change needs and do not echo values. Users can enter private values
in the dashboard env editor to keep them out of the agent conversation.

`replace_app_env` **replaces** the entire stored map, not a merge. To change one key,
read the current map, preserve unrelated entries, apply the requested change,
and send the full map. Omit a key only when deletion is intended. An empty map
clears stored vars. Preserve app signing/session secrets across deployments.

```python
current = get_stored_app_env(app_name="weather")
updated = dict(current["env_vars"])
updated["LOG_LEVEL"] = "info"
replace_app_env(app_name="weather", env_vars=updated)
```

Do not include `PORT`: the tool strips it and templates own the runtime port.
Stored vars win over same-named `create_app_deployment.env_vars` on subsequent deploys.
Deploy-time vars are not saved to this store; replacing live env can drop such
transient keys. Reconcile needed transient values before replacing the map
rather than assuming `get_stored_app_env` contains the entire live env.

Distinguish storage from application in the result:
- `live_pushed=True`: the agent received the env update and restarted the service.
- `live_pushed=False`: vars were stored, but the live app was not updated.
- `push_error`: report the live-push failure; do not claim the app uses the new
  settings just because persistence succeeded.

Frontend build-time values require `redeploy_app` on a supported deployment. `replace_app_env` only
rewrites env and restarts; it does not rerun frontend builds. Never put secrets
into browser-exposed env variables.

## PostgreSQL Connections

Databases are independent resources, not entries in the app's Add a service menu.
Use the [database reference](databases.md) for create/list/delete and the correct
connection string. Apply a requested connection change through the environment
workflow above, preserving unrelated values. A new database is empty: creation
does not migrate an existing provider's data or run the app's schema migrations.

## Shared apps (owners and members)

An app's first deployer is its owner. The owner can add members by email;
members can redeploy, stop or reboot, read status and logs, and change env
vars, the custom domain, the SSO gate, App API keys and monitoring, all on the
same stored settings the owner uses. Only an owner can destroy the app or
add/remove members. A member's redeploy still needs their own connected GitHub
account to read the repository. Membership is about managing the deployment, not
about who can pass the app's SSO gate.

```python
list_app_members(app_name="weather")
```

Returns `your_role` and each member's `email`, `role`, and `status`. `pending`
means that email has not signed in to paper-deploy yet; access starts with their
first sign-in, after which they should connect GitHub on the dashboard.

```python
add_app_member(app_name="weather", email="teammate@example.com")
```

Only on the user's explicit request, for the exact email they name. The email's
domain must be approved for paper-deploy and for the GitHub organization that
owns the app's repository; report a domain or organization refusal instead of
trying another address. Adding an existing member returns `already_member`.
There is no org-wide sharing and no tool to make someone an owner.

```python
remove_app_member(app_name="weather", email="teammate@example.com")
```

Takes effect on the member's next request. It does not revoke App API keys they
created; point the user to the dashboard to review keys. Members cannot manage
members or destroy the app: report the owner-only refusal instead of retrying.

## Container Lifecycle

Use these only for the user's intended action on the identified deployment:
all three act on the entire container, not just its app service. There is no
standalone MCP tool to stop or restart only the application process.

```python
shutdown_container(run_id="1778174516-weather")
```

Requests graceful shutdown, preserving disk. The returned `stopped` state records
the action; it is not a separate live power probe.

```python
reboot_container(run_id="1778174516-weather")
```

Requests a reboot; code, container, and URL remain the same. `restarted` is an
acknowledgment, not proof the app is healthy again. It does not pull code, rebuild,
or implement a start operation for a stopped container. There is no exposed
`start_container` tool; report that limitation instead of improvising.

```python
destroy_container(run_id="1778174516-weather")
```

Permanently deletes the container and on-container data; history is retained.
Owner only: members of a shared app are refused.
Standalone PostgreSQL databases are not deleted; deleting one is a separate explicit action.
Ensure the user intended deletion of that exact deployment. Never use destroy
as automatic repair or cleanup after a failure. DNS cleanup is best-effort and
can fail even when destroy succeeds. Stored env is retained; OAuth client cleanup
is not implemented.

Lifecycle calls need a recorded `vmid` and server-side Proxmox credentials.
Surface missing-credential/legacy-run errors to the operator; do not ask the user
to put infrastructure credentials into app env vars.
