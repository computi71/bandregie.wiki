# Installation over git

Instead of copying files, the server holds a checkout and pulls. Database, PHP
limits, permissions and TLS are the same as in the
[classic installation](Installation) — only the way the files arrive differs.

```mermaid
%%{init: {"theme": "base", "themeVariables": {
  "primaryColor": "#f8fafc", "primaryTextColor": "#0f172a", "primaryBorderColor": "#cbd5e1",
  "lineColor": "#94a3b8", "edgeLabelBackground": "#f8fafc"
}} }%%
flowchart TD
  A[git push] --> B{Path to the server}
  B -- checkout --> C[git pull]
  B -- Plesk --> D[fetch]
  D --> E[deploy]
  C --> F[Open a page]
  E --> F
  F --> G[Migrations run]
  G --> H[Check VERSION]

  classDef step fill:#f8fafc,stroke:#cbd5e1,color:#0f172a;
  classDef ask fill:#ffffff,stroke:#94a3b8,color:#0f172a;
  classDef goal fill:#e0e7ff,stroke:#818cf8,color:#1e1b4b;
  class A,C,D,E,F,G step;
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

## What to watch

- `data/` is written at runtime — uploads, attachments, backups — and must
  belong to the user the web server runs as. It is in `.gitignore` and is never
  touched by a pull.
- `app/config.php` is not in the repository either. It stays on the server
  across every update; keep both entries in `.gitignore` when you fork.
- A deploy replaces files, it does not touch the database. Migrations run by
  themselves on the next request.
