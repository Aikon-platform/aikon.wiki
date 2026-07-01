Add `manage` command to your `.bashrc`:

``` bash
echo "alias manage='front/venv/bin/python front/app/manage.py'" >> ~/.bashrc
source ~/.bashrc
```

### List applied migrations
``` bash
manage showmigrations webapp
```

### SQL on database
``` bash
manage dbshell
```

### Fake a migration
```bash
manage migrate --fake webapp 000X_migration
```
or
```sql
INSERT INTO django_migrations (app, name, applied)
VALUES ('webapp', '000X_migration', now());
```

### Check if field exists
```sql
SELECT to_regclass('webapp_model_field');
```

### List databse table
```sql
\dt
```