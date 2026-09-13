# Updating

An update replaces files. The database follows by itself: the migrations in
`app/bootstrap.php` run on the next request and are written so that they may run
twice.

```mermaid
%%{init: {"theme": "base", "themeVariables": {
  "primaryColor": "#1d4ed8", "primaryTextColor": "#ffffff", "primaryBorderColor": "#1e40af",
  "lineColor": "#64748b", "edgeLabelBackground": "#ffffff", "tertiaryTextColor": "#0f172a"
}} }%%
flowchart TD
  A[New version] --> B{Installed how?}
  B -- files --> C[Copy files over]
  B -- git --> D[git pull]
  B -- Plesk --> E[fetch, then deploy]
  C --> F[Open a page]
  D --> F
  E --> F
  F --> G[Migrations run]
  G --> H[Check VERSION]

  classDef step fill:#1d4ed8,stroke:#1e40af,color:#fff;
  classDef ask fill:#b45309,stroke:#92400e,color:#fff;
  classDef gate fill:#0f766e,stroke:#115e59,color:#fff;
  class C,D,E,G step;
  class B ask;
  class A,F,H gate;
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
