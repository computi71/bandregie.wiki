# Updating

An update replaces files. The database follows by itself: the migrations in
`app/bootstrap.php` run on the next request and are written so that they may run
twice.

```mermaid
%%{init: {"theme": "base", "themeVariables": {
  "fontFamily": "ui-sans-serif, system-ui, -apple-system, Segoe UI, Roboto, sans-serif",
  "fontSize": "15px",
  "primaryColor": "#1d4ed8", "primaryTextColor": "#ffffff", "primaryBorderColor": "#1d4ed8",
  "lineColor": "#64748b", "tertiaryColor": "#0f172a"
}} }%%
flowchart TD
  A(["Neue Fassung"]) --> B{"Wie installiert?"}
  B -- "Dateien kopiert" --> C["Dateien ersetzen"]
  B -- "git-Checkout" --> D["git pull"]
  B -- "Plesk" --> E["fetch, dann deploy"]
  C --> F(["Eine Seite aufrufen"])
  D --> F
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

## By hand

Copy the new files over the old ones, but leave two things alone:

- `data/` — uploads, attachments, backups
- `app/config.php` — database access and the keys

Then open any page. The migrations run, and `VERSION` in the served directory
tells you which version is actually live.

## Over the git connection

```
sudo -u www-data git -C /var/www/bandregie pull
```

With Plesk it is two steps, and fetching alone changes nothing on disk:

```
plesk ext git --fetch  -domain <domain> -name <repo>
plesk ext git --deploy -domain <domain> -name <repo>
cat /var/www/vhosts/<domain>/<repo>/VERSION
```

`bin/update.sh` does the pull and the deploy in one go if you want it
unattended.

## If something goes wrong

Roll back to the previous tag and open a page again:

```
sudo -u www-data git -C /var/www/bandregie checkout v<previous>
```

The migrations do not undo themselves, but they only ever add — no update
removes a column or a row.
