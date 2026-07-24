**This requires a personal - NOT SCHOOL - gmail account**, with one major requirement: **you cannot use your normal Gmail account password for authenticating your Python code to your Gmail account - see below**.

Google permanently disabled the "Less Secure Apps" setting. If you try to log into Gmail's SMTP server using your standard account password, Google will block the attempt and throw an authentication error (`SMTPAuthenticationError`).

To send emails via Python, you must use a **16-character Google App Password** instead.

---

### How to set it up today

1. **Enable 2-Step Verification:** Prerequisite.
Go to your [[Google Account Security Settings](https://myaccount.google.com/security)](https://myaccount.google.com/security) and ensure **2-Step Verification** is switched **ON**. App Passwords cannot be generated without 2-FA enabled.


2. **Generate an App Password:** 16-character secret.
Navigate directly to [[myaccount.google.com/apppasswords](https://myaccount.google.com/apppasswords)](https://myaccount.google.com/apppasswords). Enter an app name (like "Python Script") and click **Create**. Copy the generated 16-character passcode (spaces don't matter).


3. **Use the App Password in Python:** Update script credentials.
Pass your Gmail address as the username and the **16-character App Password** as your password inside your Python `smtplib` script.


---

### Working Python Code Example

Here is a standard, working Python snippet using SSL (`port 465`) and Python’s built-in `smtplib` and `email` modules:

```python
import smtplib
from email.mime.text import MIMEText
from email.mime.multipart import MIMEMultipart

# Credentials
SENDER_EMAIL = "your_email@gmail.com"
APP_PASSWORD = "xxxx xxxx xxxx xxxx"  # Replace with your 16-character App Password
RECEIVER_EMAIL = "recipient@example.com"

# Create email
message = MIMEMultipart()
message["From"] = SENDER_EMAIL
message["To"] = RECEIVER_EMAIL
message["Subject"] = "Test Email from Python"

body = "Hello! This email was sent using Python and Gmail SMTP with an App Password."
message.attach(MIMEText(body, "plain"))

# Send via Gmail SSL
try:
    with smtplib.SMTP_SSL("smtp.gmail.com", 465) as server:
        server.login(SENDER_EMAIL, APP_PASSWORD)
        server.sendmail(SENDER_EMAIL, RECEIVER_EMAIL, message.as_string())
    print("Email sent successfully!")
except Exception as e:
    print(f"Failed to send email: {e}")

```

---

> **Looking Ahead:** While App Passwords currently work for `smtplib` scripts, Google recommends using **OAuth 2.0** or the official **Gmail API** for long-term production tools. However, for simple automation scripts, cron jobs, or local projects, App Passwords remain the quickest and most popular solution.


