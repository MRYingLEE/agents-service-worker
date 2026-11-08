# Open Managed Agents

OMA is a managed agent platform that exposes a `/v1` API for agents, sessions, and environments. It can run in three deployment modes: Node self-host, Cloudflare, and browser.

## Deployment modes

**Self-host (Node)**:
OMA running as a Node.js server on infrastructure the user operates.
_Avoid_: Local mode, server mode

**Cloudflare**:
OMA running as Cloudflare Workers, Durable Objects, and containers.
_Avoid_: Hosted mode

**Browser mode**:
OMA running inside a browser tab, with its API served by a Service Worker and its code running inside a JupyterLite kernel.
_Avoid_: Local mode, offline mode, WASM mode

## Browser mode

**Kernel**:
A JupyterLite kernel that runs the OMA code. Only JavaScript kernels are supported for now.
_Avoid_: Runtime when referring to the whole environment

**Service Worker**:
The browser worker that intercepts requests to the OMA origin and forwards claimed prefixes to a kernel.
_Avoid_: Proxy, gateway

**Claim**:
A kernel's registration of a URL prefix with the Service Worker, meaning that requests under that prefix are handled by that kernel.
_Avoid_: Route, mount

**Prefix**:
A whole-segment URL path that a claim covers, such as `/v1/`.
_Avoid_: Path, base

**Runtime**:
The Web Worker inside the kernel that runs the OMA Hono app and serves claimed requests.
_Avoid_: Kernel, worker

**Bootstrap cell**:
The notebook cell that loads the OMA bundle, claims `/v1/`, and registers the Hono app with the kernel.
_Avoid_: Setup script, init

**Console**:
The OMA web UI, served as static files from the same Service Worker origin in browser mode.
_Avoid_: Dashboard, frontend

**Shim**:
A browser-side stand-in for a Cloudflare platform object, such as a Durable Object, that lets the existing OMA logic run unchanged.
_Avoid_: Mock, polyfill

**Adapter**:
A browser-side implementation of an OMA port, such as storage, clock, or sandbox, that replaces a Cloudflare or Node implementation.
_Avoid_: Driver, provider

**Workspace**:
The single local tenant that browser mode serves. There is no authentication and no workspace selection.
_Avoid_: Tenant, account, org

**Local state**:
OMA data kept in the browser origin's persistent storage. It survives a tab reload but is scoped to one browser profile.
_Avoid_: Cache, database

**Session progress**:
Session execution in browser mode runs only while the OMA tab is open.
_Avoid_: Background execution, durable run
