# Updating an instance

See [Installation](Installation) for the first setup. For an existing instance,
`bin/update.sh` pulls and deploys; the migrations in `app/bootstrap.php` run on
the next request and are written so they may run twice.
