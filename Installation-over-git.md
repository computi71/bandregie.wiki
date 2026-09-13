# Installation over git

Instead of copying files, the server holds a checkout and pulls. Database, PHP
limits, permissions and TLS are the same as in the
[classic installation](Installation) — only the way the files arrive differs.

```mermaid
%%{init: {"theme": "base", "themeVariables": {
  "fontFamily": "ui-sans-serif, system-ui, -apple-system, Segoe UI, Roboto, sans-serif",
  "fontSize": "15px",
  "primaryColor": "#1d4ed8", "primaryTextColor": "#ffffff", "primaryBorderColor": "#1d4ed8",
  "lineColor": "#64748b", "tertiaryColor": "#0f172a"
}} }%%
flowchart TD
  A(["git push"]) --> B{"Weg zum Server"}
  B -- "Checkout" --> C["git pull"]
  B -- "Plesk" --> D["plesk ext git --fetch"]
  D --> E["plesk ext git --deploy"]
  C --> F(["Eine Seite aufrufen"])
  E --> F
  F --> G["Migrationen laufen"]
  G --> H(["VERSION prüfen"])

  classDef schritt fill:#1d4ed8,stroke:#1d4ed8,color:#ffffff,rx:6,ry:6;
  classDef frage fill:#b45309,stroke:#b45309,color:#ffffff;
  classDef tor fill:#0f766e,stroke:#0f766e,color:#ffffff;
  class C,D,E,G schritt;
  class B frage;
  class A,F,H tor;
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
