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