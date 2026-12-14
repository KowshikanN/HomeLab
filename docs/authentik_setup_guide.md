# Authentik Deployment Guide

This document covers the installation and configuration of **Authentik** as a centralized Identity Provider (IdP) in a Dockerized homelab environment, along with protecting downstream applications like **Stirling-PDF** and **Dozzle** using Authentik's **Forward Auth** proxy pattern integrated into **Nginx Proxy Manager (NPM)**.

---

## 1. Architectural Overview

### How Authentik Works in Docker
Authentik deploys as a containerized stack:
- **PostgreSQL:** Stores user accounts, groups, policies, tokens, and flow configurations.
- **Authentik Server:** The API backend, administrative interface, and user authentication portal (listening by default on port `9000` for HTTP and `9443` for HTTPS).
- **Authentik Worker:** Executes background asynchronous tasks such as email delivery, certificate generation, health checks, and scheduled syncs.

### How Forward Auth Works with Nginx Proxy Manager
When protecting an application without native login (such as Stirling-PDF or Dozzle):
1. A client visits `https://pdf.homelab.example.com`.
2. Nginx Proxy Manager intercepts the incoming request via an `auth_request` directive.
3. NPM forwards the request internally to the Authentik Embedded Outpost (`/outpost.goauthentik.io/auth/nginx`).
4. **If unauthenticated (HTTP 401):** The user is redirected to Authentik's login flow (`/outpost.goauthentik.io/start`).
5. **If authenticated (HTTP 200):** Authentik approves the session, and NPM forwards the traffic upstream to the application container.

---

## 2. Authentik Stack Deployment

### Step 1: Create Project Directory
Create the project workspace on the Ubuntu host:
```bash
mkdir -p ~/docker/authentik && cd ~/docker/authentik
```

### Step 2: Download the Compose Specification
Download the Authentik Docker Compose file:
```bash
wget -O compose.yml [https://docs.goauthentik.io/compose.yml](https://docs.goauthentik.io/compose.yml)
```
- **Verification:** Run `ls -l compose.yml` to confirm the Compose file is present.

### Step 3: Launch the Authentik Stack
Start all containers in detached mode:
```bash
docker compose up -d
```
- **Verification:** Run `docker compose ps` to confirm the server, worker, and database services are running. Allow roughly 60–90 seconds on first boot for database migrations to complete.

### Step 4: Initial Administrator Onboarding
1. Navigate in your browser to (keeping the trailing slash):
   ```text
   [http://192.168.1.150:9000/if/flow/initial-setup/](http://192.168.1.150:9000/if/flow/initial-setup/)
   ```
2. Configure the administrative email address and set a strong password for the default administrator account (`akadmin`).
3. Set the **Base URL** in system settings to your HTTPS reverse proxy endpoint:
   ```text
   [https://auth.homelab.example.com](https://auth.homelab.example.com)
   ```
4. Click **Continue** and verify access to the Authentik Admin Interface.

### Step 5: Expose Authentik via Nginx Proxy Manager
Create a Proxy Host in NPM for Authentik itself:
- **Domain Name:** `auth.homelab.example.com`
- **Scheme:** `http`
- **Forward Hostname / IP:** `192.168.1.150`
- **Forward Port:** `9000`
- **Options:** Toggle **Block Common Exploits** and **Websockets Support** to **ON**.
- **SSL:** Select your SSL Certificate, then toggle **Force SSL**, **HTTP/2 Support**, and **HSTS Enabled** to **ON**.

---

## 3. Stirling-PDF Authentik Setup

Follow these steps to gate your self-hosted Stirling-PDF service behind Authentik Forward Auth.

### Phase 1: Create the Proxy Provider in Authentik
1. In the Authentik sidebar, expand **Applications** and select **Providers**.
2. Click **Create** and select **Proxy Provider**.
3. Configure the following values:
   - **Provider Name:** `Stirling PDF Provider`
   - **Authorization Flow:** `default-provider-authorization-implicit-consent` (or explicit consent)
   - **Mode:** Select **Forward auth (single application)**
   - **External host:** `https://pdf.homelab.example.com`
   - **Token validity:** `hours=24`
4. Click **Create**.

### Phase 2: Create the Application in Authentik
1. In the Authentik sidebar, navigate to **Applications -> Applications**.
2. Click **Create Application**.
3. Configure:
   - **Application Name:** `Stirling PDF`
   - **Slug:** `stirling-pdf`
   - **Provider:** Select `Stirling PDF Provider` from the dropdown.
   - **Policy engine mode:** `ANY`
4. Click **Create Application**.

### Phase 3: Bind Application to the Embedded Outpost
1. In the Authentik sidebar, go to **Applications -> Outposts**.
2. Click the edit icon (pencil) next to **authentik Embedded Outpost**.
3. In the **Available Applications** list, locate **Stirling PDF** and move it into the **Selected Applications** column on the right.
4. Click **Save Changes**.
- **Verification:** Confirm that the outpost lists **Stirling PDF** under its assigned applications.

### Phase 4: Configure Nginx Proxy Manager (NPM)
Open Nginx Proxy Manager, edit the proxy host for `pdf.homelab.example.com`, and apply the configurations below.

#### 1. General Host Details (`Details` & `SSL` Tabs)
- **Domain Name:** `pdf.homelab.example.com`
- **Scheme:** `http`
- **Forward Hostname / IP:** `192.168.1.150`
- **Forward Port:** `8085`
- **Websockets Support:** `ON`
- **SSL:** Force SSL, HTTP/2 Support, and HSTS enabled.

#### 2. Advanced Configuration (`⚙` Gear Icon Tab)
Click the gear icon on the tab bar and paste the following into the **Custom Nginx Configuration** area:

```nginx
# Increase buffer size for large headers
proxy_buffers 8 16k;
proxy_buffer_size 32k;

port_in_redirect off;

set $ak_http_host $http_host;
if ($ak_http_host = "") {
    set $ak_http_host $host;
}

# Increase upload limit for PDF operations
client_max_body_size 100M;

# Authentik Outpost endpoint (unauthenticated verification path)
location /outpost.goauthentik.io {
    proxy_pass              [http://192.168.1.150:9000/outpost.goauthentik.io](http://192.168.1.150:9000/outpost.goauthentik.io);
    proxy_set_header        Host $ak_http_host;
    proxy_set_header        X-Original-URL $scheme://$ak_http_host$request_uri;
    add_header              Set-Cookie $auth_cookie;
    auth_request_set        $auth_cookie $upstream_http_set_cookie;
    proxy_pass_request_body off;
    proxy_set_header        Content-Length "";
}

# Redirect unauthorized requests (401) to Authentik SSO flow
location @goauthentik_proxy_signin {
    internal;
    add_header Set-Cookie $auth_cookie;
    return 302 /outpost.goauthentik.io/start?rd=$scheme://$ak_http_host$request_uri;
}
```

#### 3. Custom Locations Tab (`Custom Locations`)
Click the **Custom Locations** tab and click **Add location**:
- **Location:** `/`
- **Scheme:** `http`
- **Forward Hostname / IP:** `192.168.1.150`
- **Forward Port:** `8085`
- Click the gear icon (`⚙`) next to this location rule and insert:

```nginx
auth_request     /outpost.goauthentik.io/auth/nginx;
error_page       401 = @goauthentik_proxy_signin;
auth_request_set $auth_cookie $upstream_http_set_cookie;
add_header       Set-Cookie $auth_cookie;

# Forward authenticated user identity headers upstream
auth_request_set $authentik_username $upstream_http_x_authentik_username;
auth_request_set $authentik_groups $upstream_http_x_authentik_groups;
auth_request_set $authentik_email $upstream_http_x_authentik_email;
auth_request_set $authentik_name $upstream_http_x_authentik_name;
auth_request_set $authentik_uid $upstream_http_x_authentik_uid;

proxy_set_header X-authentik-username $authentik_username;
proxy_set_header X-authentik-groups $authentik_groups;
proxy_set_header X-authentik-email $authentik_email;
proxy_set_header X-authentik-name $authentik_name;
proxy_set_header X-authentik-uid $authentik_uid;

client_max_body_size 100M;
```

5. Click **Save** in NPM.

---

## 4. Testing & Verification

1. Launch a private/incognito browser session.
2. Navigate to `https://pdf.homelab.example.com`.
3. Confirm that the browser redirects automatically to `https://auth.homelab.example.com` requesting login credentials.
4. Log in using your `akadmin` account credentials.
5. Confirm that upon successful authentication, you are redirected back to the Stirling-PDF user interface.
6. Test uploading and merging a sample PDF larger than 1MB to confirm the `client_max_body_size 100M` rule permits the transfer without throwing HTTP 413 errors.

---

## 5. Dozzle Authentik Forward Auth Setup

Follow these steps to gate your Dozzle container log viewer behind Authentik Forward Auth using Nginx Proxy Manager (NPM).

### Phase 1: Create the Proxy Provider in Authentik

1. In the Authentik sidebar, expand **Applications** and select **Providers**.
2. Click **Create** and select **Proxy Provider**.
3. Configure the following values:
   - **Provider Name:** `Dozzle Provider`
   - **Authorization Flow:** `default-provider-authorization-implicit-consent`
   - **Mode:** Select **Forward auth (single application)**
   - **External host:** `https://dozzle.homelab.example.com`
   - **Token validity:** `hours=24`
4. Click **Create**.

### Phase 2: Create the Application in Authentik

1. In the Authentik sidebar, go to **Applications -> Applications**.
2. Click **Create Application**.
3. Configure:
   - **Application Name:** `Dozzle`
   - **Slug:** `dozzle`
   - **Provider:** Select `Dozzle Provider` from the dropdown.
   - **Policy engine mode:** `ANY`
4. Click **Create Application**.

### Phase 3: Bind Application to the Embedded Outpost

1. In the Authentik sidebar, go to **Applications -> Outposts**.
2. Click the edit icon (pencil) next to **authentik Embedded Outpost**.
3. In the **Available Applications** list, select **Dozzle** and move it into the **Selected Applications** column (ensure existing apps like `Stirling PDF` remain selected as well).
4. Click **Save Changes**.
- **Verification:** Confirm that the outpost overview displays your updated count of active applications.

### Phase 4: Configure Nginx Proxy Manager (NPM)

Open Nginx Proxy Manager, edit the proxy host for `dozzle.homelab.example.com`, and apply the configurations below:

#### 1. General Host Details (`Details` & `SSL` Tabs)
- **Domain Name:** `dozzle.homelab.example.com`
- **Scheme:** `http`
- **Forward Hostname / IP:** `192.168.1.150`
- **Forward Port:** `8080`
- **Websockets Support:** **ON** *(Essential for live real-time log streaming)*
- **Block Common Exploits:** **ON**
- **SSL:** Select your certificate, toggle **Force SSL**, **HTTP/2 Support**, and **HSTS Enabled** to **ON**.

#### 2. Advanced Configuration (`⚙` Gear Icon Tab)
Click the gear icon on the tab bar and paste the following into the **Custom Nginx Configuration** area:

```nginx
# Increase buffer size for large headers
proxy_buffers 8 16k;
proxy_buffer_size 32k;

port_in_redirect off;

set $ak_http_host $http_host;
if ($ak_http_host = "") {
    set $ak_http_host $host;
}

# Authentik Outpost endpoint (unauthenticated verification path)
location /outpost.goauthentik.io {
    proxy_pass              [http://192.168.1.150:9000/outpost.goauthentik.io](http://192.168.1.150:9000/outpost.goauthentik.io);
    proxy_set_header        Host $ak_http_host;
    proxy_set_header        X-Original-URL $scheme://$ak_http_host$request_uri;
    add_header              Set-Cookie $auth_cookie;
    auth_request_set        $auth_cookie $upstream_http_set_cookie;
    proxy_pass_request_body off;
    proxy_set_header        Content-Length "";
}

# Redirect unauthorized requests (401) to Authentik SSO flow
location @goauthentik_proxy_signin {
    internal;
    add_header Set-Cookie $auth_cookie;
    return 302 /outpost.goauthentik.io/start?rd=$scheme://$ak_http_host$request_uri;
}
```

#### 3. Custom Locations Tab (`Custom Locations`)
Click the **Custom Locations** tab and click **Add location**:
- **Location:** `/`
- **Scheme:** `http`
- **Forward Hostname / IP:** `192.168.1.150`
- **Forward Port:** `8080`
- Click the gear icon (`⚙`) next to this location rule and insert:

```nginx
auth_request     /outpost.goauthentik.io/auth/nginx;
error_page       401 = @goauthentik_proxy_signin;
auth_request_set $auth_cookie $upstream_http_set_cookie;
add_header       Set-Cookie $auth_cookie;

# Forward authenticated user identity headers upstream
auth_request_set $authentik_username $upstream_http_x_authentik_username;
auth_request_set $authentik_groups $upstream_http_x_authentik_groups;
auth_request_set $authentik_email $upstream_http_x_authentik_email;
auth_request_set $authentik_name $upstream_http_x_authentik_name;
auth_request_set $authentik_uid $upstream_http_x_authentik_uid;

proxy_set_header X-authentik-username $authentik_username;
proxy_set_header X-authentik-groups $authentik_groups;
proxy_set_header X-authentik-email $authentik_email;
proxy_set_header X-authentik-name $authentik_name;
proxy_set_header X-authentik-uid $authentik_uid;
```

Click **Save** in NPM.

---

### Phase 5: Verification

1. Open a new private/incognito browser window.
2. Navigate to `https://dozzle.homelab.example.com`.
3. Confirm that you are redirected to your Authentik sign-in portal.
4. Log in with your Authentik credentials.
5. Verify that you land in the Dozzle dashboard and that live log scrolling updates automatically without WebSocket disconnection errors.