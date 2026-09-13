# Installation over git

Instead of copying files, the server holds a checkout and pulls. Database, PHP
limits, permissions and TLS are the same as in the
[classic installation](Installation) — only the way the files arrive differs.

```mermaid
%%{init: {"theme": "base", "themeVariables": {
  "primaryColor": "#f8fafc", "primaryTextColor": "#0f172a", "primaryBorderColor": "#cbd5e1",
  "lineColor": "#94a3b8", "edgeLabelBackground": "#f8fafc"
}} }%%
flowchart LR
  A[git push] --> B{Path to the server}
  B -- checkout --> C[git pull]
  B -- Plesk --> D["fetch, then deploy"]
  C --> F["Open a page: migrations run"]
  D --> F
  F --> H[Check VERSION]

  classDef step fill:#f8fafc,stroke:#cbd5e1,color:#0f172a;
  classDef ask fill:#ffffff,stroke:#94a3b8,color:#0f172a;
  classDef goal fill:#e0e7ff,stroke:#818cf8,color:#1e1b4b;
  class A,C,D,F step;
  class B ask;
  class H goal;
```

## Checkout on the server

Clone into the directory the web server serves, as the user the web server runs
as:

```
sudo -u www-data git clone https://github.com/computi71/bandregie.git /var/www/bandregie
```

`app/config.php` is not in the repository and stays where it is; everything
else comes from the checkout. A new version is then one command:

```
sudo -u www-data git -C /var/www/bandregie pull
```

Nothing else is needed: the migrations in `app/bootstrap.php` run on the next
request, and they are written so that they may run twice.

## With Plesk's git extension

Plesk keeps its own copy and deploys from it into the document root. **Two
steps** — fetching alone changes nothing on disk:

```
plesk ext git --fetch  -domain <domain> -name <repo>
plesk ext git --deploy -domain <domain> -name <repo>
```

Afterwards read `VERSION` from the deployed directory, not from the repository:
that is the only thing that proves the deploy step ran.

```
cat /var/www/vhosts/<domain>/<repo>/VERSION
```

In the extension, "Deployment mode: automatic" does both steps on every push;
"manual" leaves the second one to you.

Two things bite when the repository is created from the command line:

**The target directory has to exist first.** Creating the repository in
automatic mode against a path that is not there fails with `fatal: this
operation must be run in a work tree`, and leaves a half-made repository behind
that has to be removed by hand. Create the directory as the domain's system
user, create the repository in manual mode, then fetch and deploy once:

```
sudo -u <domain-user> mkdir -p /var/www/vhosts/<domain>/bandregie
plesk ext git --create -domain <domain> -name bandregie   -deployment-path /bandregie   -remote-url https://github.com/computi71/bandregie.git   -active-branch main -deployment-mode manual
plesk ext git --fetch  -domain <domain> -name bandregie
plesk ext git --deploy -domain <domain> -name bandregie
```

**The document root is given relative to the domain directory.** Bandregie is
served from `httpdocs` *inside* the checkout, so the domain has to point there:

```
plesk bin site --update <domain> -www-root /bandregie/httpdocs
```

Passing the full path instead doubles it — Plesk stores
`/var/www/vhosts/<domain>/var/www/vhosts/<domain>/bandregie/httpdocs` and the
site answers with the default page. Check what was stored:

```
plesk db -Ne 'SELECT h.www_root FROM domains d JOIN hosting h ON h.dom_id = d.id WHERE d.name = "<domain>"'
```

## What to watch

- `data/` is written at runtime — uploads, attachments, backups — and must
  belong to the user the web server runs as. It is in `.gitignore` and is never
  touched by a pull.
- `app/config.php` is not in the repository either. It stays on the server
  across every update; keep both entries in `.gitignore` when you fork.
- A deploy replaces files, it does not touch the database. Migrations run by
  themselves on the next request.
