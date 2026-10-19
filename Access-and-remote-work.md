<!--
triggers:
  MAST_control:
    - root/etc/nginx/conf.d/mast-ns-control.conf
  MAST_gui:
    - accounts/views.py
    - MAST_gui/settings.py
  MAST_common:
    - docs/scripting-the-api.md
  mast-claude-config:
    - memory/feedback_github_ssh_proxy.md
    - memory/feedback_weizmann_proxy.md
    - memory/feedback_no_proxy.md
-->

# Access and remote work

How to get to MAST systems: the dashboard, the unit and spectrograph services, GitHub, and the machines' desktops.

## The MAST dashboard

The dashboard (MAST_gui, a Django app) is served by nginx on the site control host:

**https://mast-ns-control.weizmann.ac.il/mast-dash/**

Plain `http://` and the bare host both redirect there.

> **Unverified:** the old MAST_gui wiki said the dashboard is reachable "while within the Weizmann VPN". The current network position (campus, VPN, or site only) has not been rechecked since the dashboard moved off the retired `mast-wis-control`.

> **Unverified:** the host's certificate is issued by a MAST-local CA ([`root/usr/local/share/ca-certificates/mast-local-ca.crt`](https://github.com/The-MAST-project/MAST_control/blob/master/root/usr/local/share/ca-certificates/mast-local-ca.crt) in MAST_control), so a browser that does not trust that CA shows a certificate warning.

### Signing up

Only registered, approved users can sign in.

1. Open the dashboard and choose **Signup**.
2. Either sign up through a social provider (**Google**, **GitHub** or **ORCID**), which is encouraged, or create a local username and password.
3. A local account needs a valid email address. Click the verification link that arrives; the page then says the account is awaiting admin approval.
4. A MAST administrator approves or rejects the request. Either way, an email follows.
5. Once approved, choose **Signin**.

Signing in before approval shows *"Your account is awaiting admin approval."* Report dashboard problems on [MAST_gui issues](https://github.com/The-MAST-project/MAST_gui/issues).

## Reaching a unit or the spectrograph from outside Neot Smadar

The site gateway lets SSH (22) and the unit port (8000) through, but filters the spectrograph (8001) and control (8002) ports. The supported way in is an **SSH tunnel through `mast-ns-control`**, which sits on the units' network:

```bash
ssh -N -L 18001:mast-ns-spec:8001 mast-ns-control     # the spectrograph
ssh -N -L 18000:mast01:8000       mast-ns-control     # one unit
```

Leave the command running, then talk to the local end, for example `http://127.0.0.1:18001/docs` for the spectrograph's Swagger page. Each service needs its own forward on its own local port.

Keep the login in `~/.ssh/config` rather than in any script:

```
Host mast-ns-control
    HostName mast-ns-control.weizmann.ac.il
    User <your MAST login>
    IdentityFile ~/.ssh/id_ed25519
    ServerAliveInterval 30
```

Ask a MAST administrator for an account. A tunnel adds no authentication and does not put you on site: read *Before commanding hardware* in the API guide first. The full client contract is [docs/scripting-the-api.md](https://github.com/The-MAST-project/MAST_common/blob/master/docs/scripting-the-api.md) in MAST_common.

## The Weizmann proxy

The institute's HTTP proxy is `bcproxy.weizmann.ac.il:8080` (no credentials). Whether to use it depends on **where the machine is**, not what it is for:

| Where | Proxy | Notes |
|---|---|---|
| Campus wired or Wi-Fi, or the Weizmann VPN | on | Direct egress also works on campus |
| Neot Smadar site network | on | The proxy is the **only** way out; auto-discovery cannot fetch its config there, so set it by hand |
| Home without VPN, or an isolated bench | off | The proxy is unreachable |

Things that save time:

- **A wrong setting hangs; it does not error.** The proxy times out rather than refusing, so "a download that never finishes" is a proxy question first.
- **Each OS has several independent proxy surfaces.** Browsers and GUI apps read the system settings; `curl`, `git`, `pip`/`uv` and Python read `http_proxy` / `https_proxy` / `no_proxy`. Setting one does not set the other.
- **Always bypass the site's internal hosts.** Put the unit and site host names (and the site subnet) in `no_proxy`, or a request *to a unit* goes through the proxy and never answers. For a single command: `curl --noproxy '*' http://127.0.0.1:8000/...`.
- Prefer exporting the variables in the shell that needs them over a permanent line in `~/.zshrc` / `~/.bashrc`; a leftover proxy is the classic "everything hangs once I leave campus" failure.
- `ssh` and `scp` read none of the proxy settings.

Minimal shell setting (macOS / Linux):

```bash
export http_proxy=http://bcproxy.weizmann.ac.il:8080
export https_proxy=$http_proxy
export no_proxy=localhost,127.0.0.1,::1,.local,.weizmann.ac.il,<site subnet>
```

Provisioned unit computers ship with the proxy on, which is the posture they need at the site.

## GitHub from MAST machines

Outbound port 22 is blocked from the observatory and Weizmann machines, and direct HTTPS to github.com times out. Two working routes:

**HTTPS through the proxy.** Set `https_proxy` / `http_proxy` for the command (environment variables, not `git config http.proxy`), then run git as usual. Do not try direct first.

**SSH over port 443 through the proxy** (preferred: no token on disk). In `~/.ssh/config`:

```
Host github.com
    HostName ssh.github.com
    Port 443
    User git
    IdentityFile ~/.ssh/<this machine's key>
    IdentitiesOnly yes
    ProxyCommand nc -X connect -x bcproxy.weizmann.ac.il:8080 %h %p
    ServerAliveInterval 30
    ServerAliveCountMax 3
```

Register the machine's public key on GitHub (one key per machine), check with `ssh -T git@github.com`, then point remotes at `git@github.com:The-MAST-project/<repo>.git`. The `gh` CLI still needs its own token for API calls.

> **Unverified:** `nc -X connect` is OpenBSD netcat (macOS, most Linux). The equivalent `ProxyCommand` on the Windows unit computers has not been documented.

## Remote desktop: NoMachine

PWI4, PHD2 and the unit application are GUI programs, so interactive work on a unit goes through **NoMachine** rather than SSH. Every unit computer and both site hosts (`mast-ns-control`, `mast-ns-spec`) run a NoMachine server on port **4000**.

- Connect with the NoMachine client to the host name (for example `mast01`), from a network that can reach it.
- `mast-ns-control` runs the free NoMachine edition, which allows **one concurrent connection**. Repeated retries against it collide and end with *"Connection limit reached"*, which is not a licensing fault.
- If a connection fails, see [Troubleshooting](Troubleshooting).

> **Unverified:** whether port 4000 is reachable from campus or the VPN directly, or only through an SSH tunnel via `mast-ns-control` (`ssh -N -L 14000:mast01:4000 mast-ns-control`, then connect the client to `127.0.0.1:14000`).
