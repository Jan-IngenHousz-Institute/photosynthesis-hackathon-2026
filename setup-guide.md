# Photosynthesis Hackathon 2026 - Platform Setup

This guide walks you through setting up your AWS account and accessing Databricks for the [Photosynthesis Hackathon](https://computational-biology-aachen.github.io/2026-photosynthesis-hackathon/) (March 9-13, IITA Accra, Ghana).

You should have received two emails from AWS - follow the steps below to get set up.

> **Don't worry if Databricks feels unfamiliar!** We'll share more information about the platform and the datasets in the coming weeks. There will also be hands-on workshops during the first days of the event to get everyone up to speed.

---

## Part 1: Verify Email & Set Password

### 1. Open the "Verify your email" email

Check your inbox for an email from `no-reply@login.awsapps.com`. Click it to open.

![Gmail inbox with verification email](images/img-003.png)

### 2. Click "Verify your email address"

Click the blue button. The link expires in 7 days.

![AWS verification email](images/img-004.png)

### 3. Click "Login"

You'll see a confirmation message. Click **Login** to continue.

![Email verified](images/img-005.png)

### 4. Open the "Reset your password" email

Go back to your inbox and open the second AWS email about resetting your password.

![Password reset email in inbox](images/img-007.png)

### 5. Click "Reset password"

Click the orange button. This link expires in 1 hour.

![Reset password email](images/img-008.png)

### 6. Create your password

Enter a new password. **Important:** Note your username (e.g., `DH0022`) - you'll need it to sign in.

![Password reset form](images/img-009.png)

---

## Part 2: Sign In & Set Up MFA

### 7. Enter your username

Go to the AWS sign-in page and enter your username (format: `DH00XX`).

![AWS sign in](images/img-013.png)

### 8. Enter your password

Enter the password you just created and click **Sign in**.

![Enter password](images/img-014.png)

### 9. Select "Authenticator app"

AWS requires MFA. Choose **Authenticator app** and click **Next**.

![MFA device selection](images/img-018.png)

### 10. Scan the QR code

1. Install an authenticator app (Google Authenticator, Duo Mobile, or Authy)
2. Click **Show QR code**
3. Scan the QR code with your app

![QR code setup](images/img-019.png)

### 11. Enter the code and assign MFA

Enter the 6-digit code from your app and click **Assign MFA**.

![Enter authenticator code](images/img-021.png)

### 12. Done!

Click **Done** to finish MFA setup.

![MFA complete](images/img-022.png)

---

## Part 3: Access Databricks

### 13. Open Databricks from AWS portal

From the AWS access portal, click the **Databricks** application.

![AWS access portal](images/img-026.png)

### 14. Select the workspace

Click **open-jii-databricks-workspace-sandbox**.

![Workspace selector](images/img-027.png)

### 15. Go to Workspace

In Databricks, click **Workspace** in the left sidebar.

![Databricks home](images/img-028.png)

### 16. Open the Shared folder

Expand **Workspace** and click **Shared**.

![Shared folder](images/img-030.png)

### 17. Explore the hackathon notebooks

You'll find shared notebooks including **Welcome_to_openJII_Data_Hackathon_2026**. These are work-in-progress - feel free to explore and clone them to your own workspace.

![Hackathon notebooks](images/img-031.png)

---

## Quick Reference

| Resource          | Link                                                                          |
| ----------------- | ----------------------------------------------------------------------------- |
| AWS Portal        | https://d-9067d300dc.awsapps.com/start/#/?tab=applications                    |
| Hackathon Website | https://computational-biology-aachen.github.io/2026-photosynthesis-hackathon/ |

## Troubleshooting

- **Can't find emails?** Check spam. Sender is `no-reply@login.awsapps.com`
- **MFA code not working?** Make sure your phone's time is synced correctly
- **Forgot username?** It's in format `DH00XX` (shown on password reset page)
