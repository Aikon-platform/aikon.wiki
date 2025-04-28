Upon sending a treatment request, users can check a **Notify by email** box to receive a message on the email address linked to the account when the task is completed. At the end of the [task workflow](https://github.com/Aikon-platform/aikon-api/wiki#task-workflow), the user receives an email about the exit status of the requested treatment (SUCCESS or ERROR), and additional logging information if the task exited with an error.
# SMTP Server Setup
To handle the mail transfer, we rely on the Gmail SMTP server to avoid the emails being classified as spam. **A Gmail address is required to proceed.**
## Gmail Configuration
- Enable [two-step authentication](https://safety.google/security/security-tips/) for the account you wish to use
- Create an [app password](https://myaccount.google.com/apppasswords) linked to your account
The generated password is used in the platform dotenv `.env` file.
## Setting Variables
### `.env`
In the [`.env` file](https://github.com/Aikon-platform/aikon/blob/d6f0607174e91affb73084accf6c522ba5c93dee/front/app/config/.env.template#L85), add your Gmail address and app password to the environment variables:
```python
# SMTP server domain
EMAIL_HOST=smtp.gmail.com

# Email address to send alert emails
EMAIL_HOST_USER=app_name@mail.com

# App password for email address
EMAIL_HOST_PASSWORD=
```
### Settings
In the platform [settings](https://github.com/Aikon-platform/aikon/tree/main/front/app/config/settings), the Django backend is defined by the `EMAIL_BACKEND` variable.
#### `dev.py`
```python
EMAIL_BACKEND = "django.core.mail.backends.console.EmailBackend"
```
#### `prod.py`
Default variables are defined in the [`prod.py` settings file](https://github.com/Aikon-platform/aikon/blob/main/front/app/config/settings/prod.py). The port 587 is attributed to the email server, but another port can be set by adding a `EMAIL_PORT` variable in the `.env` file.
```python
EMAIL_HOST_USER = ENV("EMAIL_HOST_USER", default=ADMIN_EMAIL)
ADMINS = [(f"{APP_NAME} admin", ADMIN_EMAIL)]

EMAIL_BACKEND = "django.core.mail.backends.smtp.EmailBackend"
EMAIL_USE_TLS = True
EMAIL_HOST = ENV("EMAIL_HOST", default="localhost")
EMAIL_PORT = ENV("EMAIL_PORT", default=587)
EMAIL_HOST_PASSWORD = ENV("EMAIL_HOST_PASSWORD", default="")
DEFAULT_FROM_EMAIL = ENV("DEFAULT_FROM_EMAIL", default=f"noreply@{APP_NAME}.com")
SERVER_EMAIL = ENV("SERVER_EMAIL", default=EMAIL_HOST_USER)
```
# Implementation: [`treatment.py`](https://github.com/Aikon-platform/aikon/blob/main/front/app/webapp/models/treatment.py)
The email notification functionalities are linked to the `Treatment` class
