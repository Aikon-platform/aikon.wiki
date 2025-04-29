# Email Notification for Treatments 📬
In the treatment request form, users can check a **Notify by email** box to receive a message on the email address linked to the account when the task is completed. At the end of the [task workflow](https://github.com/Aikon-platform/aikon-api/wiki#task-workflow), the user receives an email about the exit status of the requested treatment (SUCCESS or ERROR), and additional logging information if the task exited with an error.

![Screenshot from 2025-04-28 11-23-38](https://github.com/user-attachments/assets/6ab4c7b8-d02f-4ed6-8d5d-c1ec10af9290)

## SMTP Server Setup
To handle the mail transfer, we rely on the Gmail SMTP server to avoid the emails being classified as spam. **A Gmail address is required to proceed.**

### Gmail Configuration
- Enable [two-step authentication](https://safety.google/security/security-tips/) for the account you wish to use
- Create an [app password](https://myaccount.google.com/apppasswords) linked to your account

The generated password is used in the platform dotenv `.env` file.
### Institutional SMTP Server
under construction
## Setting Variables
### SMTP Authentication
In the [`.env` file](https://github.com/Aikon-platform/aikon/blob/d6f0607174e91affb73084accf6c522ba5c93dee/front/app/config/.env.template#L85), update the environment variables with your configuration.

```python
# SMTP server domain
EMAIL_HOST=smtp.gmail.com

# Email address to send alert emails
EMAIL_HOST_USER=app_name@mail.com

# App password for email address
EMAIL_HOST_PASSWORD=yourapppassword
```

- `EMAIL_HOST`: SMTP server used for sending email. For Gmail, use `smtp.gmail.com`
- `EMAIL_HOST_USER`: Username for the SMTP server. For Gmail, use the Gmail address used to generate the app password
- `EMAIL_HOST_PASSWORD`: Password for the SMTP server. For Gmail, use the app password generated in the previous step

⚠️ If the `EMAIL_HOST_USER` and the `EMAIL_HOST_PASSWORD` are not set, Django will not attempt to send emails.

In the platform [settings](https://github.com/Aikon-platform/aikon/tree/main/front/app/config/settings), the Django email back end is defined by the `EMAIL_BACKEND` variable.

- `EMAIL_BACKEND`: Handles the sending of an email. AIKON uses the default Django email back end ([official documentation](https://docs.djangoproject.com/en/5.1/topics/email/#topic-email-backends))

#### `dev.py`
```python
EMAIL_BACKEND = "django.core.mail.backends.console.EmailBackend"
```

#### `prod.py`
In production, default variables are defined in the [`prod.py` settings file](https://github.com/Aikon-platform/aikon/blob/main/front/app/config/settings/prod.py). 

- `EMAIL_USE_TLS`:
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

## Implementation: [`treatment.py`](https://github.com/Aikon-platform/aikon/blob/main/front/app/webapp/models/treatment.py)
The email notification functionalities are linked to the `Treatment` class
