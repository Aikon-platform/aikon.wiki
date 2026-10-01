# Email Notification for Treatments 📬
In the treatment request form, users can check a **Notify by email** box to receive a message on the email address linked to the account when the task is completed. At the end of the [task workflow](https://github.com/Aikon-platform/aikon-api/wiki#task-workflow), the user receives an email about the exit status of the requested treatment (SUCCESS or ERROR), and additional logging information if the task exited with an error.

![Screenshot from 2025-04-28 11-23-38](https://github.com/user-attachments/assets/6ab4c7b8-d02f-4ed6-8d5d-c1ec10af9290)

---

## SMTP Server Setup: Gmail Configuration

To handle the mail transfer, we rely on the Gmail SMTP server to avoid the emails being classified as spam. **A Gmail address is required to proceed.**

- Enable [two-step authentication](https://safety.google/security/security-tips/) for the account you wish to use
- Create an [app password](https://myaccount.google.com/apppasswords) linked to your account

The generated password is used in the platform `.env` file.

```bash
# SMTP server domain
EMAIL_HOST=smtp.gmail.com

# Email address to send alert emails
EMAIL_HOST_USER=your_address@gmail.com

# App password for email address
EMAIL_HOST_PASSWORD=yourapppasswordwithoutspaces
```

#### Troubleshooting

**Connection unexpectedly closed:** Add permit to firewall

```bash
$ telnet [smtp.gmail.com](http://smtp.gmail.com/) 587
Trying 64.233.167.108...
Connected to [smtp.gmail.com](http://smtp.gmail.com/).
Escape character is '^]'.
Connection closed by foreign host.
```
Ask the webmaster to allow to in firewall

**Proxy resolution:** configure `extra_host`
See : [Mapping SMTP server to IP](https://github.com/Aikon-platform/aikon/wiki/Docker-deploy#configure-extra_hosts)

---

## SMTP Server Setup: Institutional SMTP Server

This section describes how to setup your own email server (or your institution's) through Docker. 

At a high level, we have:
- a **Dockerized Django app** can send mail to the host machine (all localhost)
- a **Postfix instance** on the host can deliver this mail to actual users (non localhost) 
- an **institutionnal sender email** (having an institutional email allows to not have your messages end up in user's spam folder)

What we want to achieve is:

```
django container
    ↓
connects to host.docker.internal:25 (port 25 on the host)
    ↓
host Machine's SMTP server (Postfix)
    ↓
SMTP relay routes email to remote addresses
```

### Test email-sending on the host

Test if the SMTP port is accessible (common ports: `25`, `465`, `587`, `2525`):
```bash
telnet localhost 25
```

Once connected **you know that your SMTP port is `25`**.

**Send a test email** by entering one by one the following lines:

```
EHLO localhost
MAIL FROM:<noreply@your-institution.domain>
RCPT TO:<your.email@domain.com>
DATA
Subject: Test
Hi there :)
.
QUIT
```

**Replace**:
- `noreply@your-institution.domain` with your institution's sender address (e.g. `noreply@enpc.fr`)
- `your.email@domain.com` with the email address you want to receive the mail on.

If the test email is received, then **you can send mail from your host machine**.

### Docker/Django configuration

You can send mail to remove addresses using SMTP. Now, you need to **reach the host machine's SMTP from a Dockerized Django app** (container name: `web`).

1. **In the Docker compose, configure `web`'s `extra-hosts`**. We add to [`compose.prod.yml`](https://github.com/Aikon-platform/aikon/blob/main/docker/compose.prod.yml) the following block. This allows requests made inside the Docker container to reach the host machine (`host-gateway` is resolved to the host's IP address)

```yml
x-prod-hosts: &prod-hosts
  extra_hosts:
    - "host.docker.internal:host-gateway"

serivces:
  web:
    <<: *prod-hosts
```

2. **Configure the app's `.env` with your SMTP settings**. This will define how mails are sent from the Django app. Disabling TLS (`EMAIL_USE_TLS=False`) is fine and necessary: Django SMTP requests stay on localhost.

```bash
EMAIL_USE_TLS=False              # disable TLS
EMAIL_HOST=host.docker.internal  # send SMTP requests from the Django app to the host's localhost
EMAIL_PORT=25                    # our SMTP server runs on port 25. change if needed   
EMAIL_HOST_USER=                 # username to login to the SMTP server. might need to leave empty, depending on your SMTP's server setup
EMAIL_HOST_PASSWORD=             # password to login to the SMTP server.  might need to leave empty, depending on your SMTP's server setup
DEFAULT_FROM_EMAIL=noreply@your-institution.domain  # address from which your mails will be sent
```

### Postfix-Docker communication

1. **Get your Docker network's subnet** (in the examples below, `172.18.0.0/16`)

```bash
# change network name from `aikon_aikon` to whatever you actually use.
docker network inspect aikon_aikon --format '{{(index .IPAM.Config 0).Subnet}}'
```

2. **Allow Docker subnet in Postfix**

```bash
# edit config
sudo vim /etc/postfix/main.cf 

...
# edit the following lines in main.cf
mynetworks = <...> 172.18.0.0/16  # add your IP address to `mynetworks`
inet_interfaces = all  # allow `mynetworks` to communicate with remote 
...

# reload the config
sudo postfix reload
```

3. **(Optional) Allow SMTP queries in your firewall**. In our case, the firewall is UFW.

```bash
# obviously, use your actual IP address
sudo ufw allow from 172.18.0.0/16 to any port 25
```

### Test it !

Once everything is set up, **test the configuration** using the [`test_email`](https://github.com/Aikon-platform/aikon/blob/main/front/app/webapp/management/commands/test_email.py) 
command (your Dockerized AIKON app must be running).

```bash
# obviously, replace your.email@domain.com  with your mail
docker exec aikon-web-1 /home/aikon/.venv/bin/python /home/aikon/app/manage.py test_email --to your.email@domain.com
```

---

## Django config for emails

### Email variables

In the [`.env` file](https://github.com/Aikon-platform/aikon/blob/d6f0607174e91affb73084accf6c522ba5c93dee/front/app/config/.env.template#L85), update the environment variables with your configuration.

```python
# Gmail uses 587 for TLS, 465 for SSL
EMAIL_PORT="587"

# SMTP server domain
EMAIL_HOST=smtp.gmail.com

# username to login to the SMTP server
EMAIL_HOST_USER=app_name@mail.com

# password to login to the SMTP server
EMAIL_HOST_PASSWORD=yourapppassword

# set to False if you use an institutional server
EMAIL_USE_TLS=True
```

- `EMAIL_HOST`: SMTP server used for sending email. For Gmail, use `smtp.gmail.com`
- `EMAIL_HOST_USER`: Username for the SMTP server. For Gmail, use the Gmail address used to generate the app password
- `EMAIL_HOST_PASSWORD`: Password for the SMTP server. For Gmail, use the app password generated in the next step

In the platform [settings](https://github.com/Aikon-platform/aikon/tree/main/front/app/config/settings), the Django email back end is defined by the `EMAIL_BACKEND` variable: it handles the sending of an email. AIKON uses the default Django email back end ([official documentation](https://docs.djangoproject.com/en/5.1/topics/email/#topic-email-backends))

### Context specific configs

If you're building for `prod` or `dev`, different setups are used. See [`front/app/config/settings/`](https://github.com/Aikon-platform/aikon/tree/main/front/app/config/settings).

#### [`dev.py`](https://github.com/Aikon-platform/aikon/tree/main/front/app/config/settings/dev.py)

In dev mode, emails are just printed to the console.

```python
EMAIL_BACKEND = "django.core.mail.backends.console.EmailBackend"
```


#### [`prod.py`](https://github.com/Aikon-platform/aikon/tree/main/front/app/config/settings/prod.py)

In production, we actually send mail to remote addresses. 

- `EMAIL_USE_TLS`: as said above, should be `False` if using an institutional server, `True` otherwise.
- `EMAIL_PORT`: Port 587 is attributed to the email server, but another port can be set by adding a `EMAIL_PORT` variable in the `.env` file.

```python
EMAIL_BACKEND = "django.core.mail.backends.smtp.EmailBackend"
EMAIL_USE_TLS = True
EMAIL_HOST = ENV("EMAIL_HOST", default="localhost")
EMAIL_PORT = ENV("EMAIL_PORT", default=587)
EMAIL_HOST_USER = ENV("EMAIL_HOST_USER")
EMAIL_HOST_PASSWORD = ENV("EMAIL_HOST_PASSWORD", default="")
```

### Email Address

The `EMAIL_HOST_USER` defined in the `.env` is used:
- As contact email for the superadmin
- To receive logging alerts from Django in production
- To send automatic emails from the platform (password reset, task completion...)
- For users to contact the team for support

A default `CONTACT_MAIL` based on the `EMAIL_HOST_USER` is defined in the `base.py`. To set a different contact email from the host user, a `CONTACT_EMAIL` variable can be added to the `.env`.

```python
EMAIL_HOST_USER = ENV("EMAIL_HOST_USER")
CONTACT_MAIL = ENV("CONTACT_EMAIL", default=EMAIL_HOST_USER)
```

In the `prod.py` settings file, the `ADMIN_EMAIL` variable is defined based on this `CONTACT_EMAIL`.

```python
ADMIN_EMAIL = CONTACT_MAIL
ADMINS = [(f"{APP_NAME} admin", ADMIN_EMAIL)]
```

---

## Implementation: [`treatment.py`](https://github.com/Aikon-platform/aikon/blob/main/front/app/webapp/models/treatment.py)

The email notification functionalities are linked to the [`Treatment` model](https://github.com/Aikon-platform/aikon/blob/d6f0607174e91affb73084accf6c522ba5c93dee/front/app/webapp/models/treatment.py#L47). For each treatment instance, the user can request an email notification through a boolean field.

```python
class Treatment(AbstractSearchableModel):
    class Meta:
    ...
    notify_email = models.BooleanField(
        default=True,
        verbose_name=get_name("notify_email"),
        blank=True,
        help_text="Send an email when the task is finished"
        if APP_LANG == "en"
        else "Envoyer un email lorsque la tâche est terminée",
    )
```

This information is circulated as a parameter of the request sent to the API, and returned to the front with the task results. After the [results are processed](https://github.com/Aikon-platform/aikon/blob/d6f0607174e91affb73084accf6c522ba5c93dee/front/app/webapp/models/treatment.py#L300), this information is used to send an email to the user if requested, with either [a success or an error message](https://github.com/Aikon-platform/aikon/blob/d6f0607174e91affb73084accf6c522ba5c93dee/front/app/webapp/models/treatment.py#L328).

```python
def on_task_success(self, data, request=None):
        """
        Handle the end of the task
        """
        self.terminate_task(
            "SUCCESS", message=data.get("message"), notify=data.get("notify")
        )

        if request:
            flash_msg = (
                f"The requested task was completed.\n{data.get('message', '')}"
                if APP_LANG == "en"
                else f"La tâche demandée a été complétée.\n{data.get('message', '')}"
            )
            messages.warning(request, flash_msg)

    def on_task_error(
        self, data, request=None, exception: Exception = None, completed=True
    ):
        """
        Handle the end of the task
        """
        log(data.get("error", "Unknown error"), exception=exception)

        if completed:
            self.terminate_task(
                "ERROR",
                error=data.get("error", "Unknown error"),
                notify=data.get("notify"),
            )

        if request:
            flash_msg = (
                f"The requested task encountered an error during execution."
                f"\n{data.get('error', 'Unknown error')}"
                if APP_LANG == "en"
                else f"La tâche demandée a rencontré une erreur lors de son exécution."
                f"\n{data.get('error', 'Unknown error')}"
            )
            messages.warning(request, flash_msg)
```

The content of the email is defined in the [`terminate_task()` method](https://github.com/Aikon-platform/aikon/blob/d6f0607174e91affb73084accf6c522ba5c93dee/front/app/webapp/models/treatment.py#L369). It provides information on the treatment (type, id number), and provides the users with the error message if the treatment exited with an error.

```python
msg = f"\n\nMessage: {error or message}." if (error or message) else ""
email = (
    f"Dear {APP_NAME.upper()} user,\n\n"
    f"The {self.task_type} task (#{self.id}) you requested on the {APP_NAME.upper()} platform "
    f"was completed with the status {self.status}.{msg}"
    f"\n\nBest,\nthe {APP_NAME.upper()} team."
)
```

The email is sent using the `send_mail()` function from Django email package. The email is sent to the email address of the user who requested the treatment, from the `CONTACT_MAIL` defined in the settings.

```python
send_mail(
    f"[{APP_NAME.upper()} {self.task_type}] Task {self.status.lower()}",
    email,
    CONTACT_MAIL,
    [self.requested_by.email],
    fail_silently=False,
)
```

⚠️ If no email address is attached to the user account, an error is logged.
