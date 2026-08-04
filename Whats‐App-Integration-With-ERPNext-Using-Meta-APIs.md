### Prerequisites

1. Facebook account or managed Meta account [Link](https://business.facebook.com/business/loginpage/?next=https%3A%2F%2Fdevelopers.facebook.com%2Fapps#)
2. WhatsApp number that is not active on either WhatsApp Business or WhatsApp Messenger
3. Business proof of the client, required at the time of Business Verification:
   - **Indian client:** GST Certificate
   - **Foreign client:** Whatever proof works in their country — e.g. VAT Certificate for Saudi Arabia (KSA), Company Registration Document, Company Bank Statement, Utility Bill
4. Debit/Credit Card, required for Payment Method setup. Use a credit card if one is available.

Pricing Link Per Message: [Link](https://whatsappbusiness.com/products/platform-pricing/#rates)

> **Which path do I follow?**
>
> - **Indian client, and you already manage their Meta Business Portfolio directly** → start at **Phase 1**.
> - **Foreign client** (or any client whose Business Portfolio you don't already have admin access to) → start at **Phase 0** to get invited into their portfolio first.

---

### Phase 0: Client-Side Preparation (Foreign / Non-Indian Clients Only)

_Skip this phase for Indian clients you already manage directly — go to Phase 1._

The client does this themselves, in their own country:

- Client creates a personal Facebook account (if they don't have one) and secures it with 2FA.
- Client creates a Business Portfolio at [business.facebook.com](https://business.facebook.com), setting **country** to their own country and the **legal business name** exactly as it appears on their CR / VAT certificate.
- Client adds your GreyCube account as an Admin (Business Settings → Users → People), or shares the portfolio with your Business Manager via Partners.

**What to tell your client to do:**

Have the client log into their Meta Business Manager (business.facebook.com) in their own country and:

1. Go to **Business Settings → Users → People**.
2. Click **Invite People**.
3. Enter the email address tied to your Facebook Developer account (e.g. `dev.greycube@gmail.com`). This email must already be registered on the Meta Developer Portal.
4. Select **Full Control / Admin Access** — this is critical so you can create apps, assign assets, and manage API tokens.
5. Click **Send Invitation**.

**What you need to do next:**

1. Open the invited email's inbox to find Meta's invitation email. Open the invite link in a browser where your active Facebook account is logged in, accept all permissions, and finish setting your name if prompted.
2. Click **Get Started** / accept the invitation while logged into that Facebook account.
3. Go back to the [Meta Developer Portal](https://developers.facebook.com/apps).
4. On the left sidebar, under **Business portfolio**, open the dropdown — the client's Business Manager portfolio will now be listed alongside your existing ones.
5. Select their business portfolio, click **Create App**, and proceed with WhatsApp Cloud API setup from Phase 1.

---

### Phase 1: Create Meta Developer Account

> If you're already registered (e.g. for a previous client), skip straight to [developers.facebook.com/apps](https://developers.facebook.com/apps) and switch the Business Portfolio selector to the new client's portfolio — see Phase 0, step 4, for foreign clients.

1. Go to the official Meta Developers portal:
   - [Meta for Developers](https://developers.facebook.com)

2. Click **Get Started**.

3. Verify your account by completing the following:
   - Mobile number verification
   - Email verification
   - Enable Two-Factor Authentication (mandatory)

4. Accept the Developer Terms and complete the registration.

---

### Phase 2: Create Meta App

Inside the **Developer Dashboard**:

**My Apps → Create App**

[Link to App Dashboard](https://developers.facebook.com/apps)

1. Enter the **App Name** and **Contact Email**.

<img width="100%" height="100%" alt="image" src="https://github.com/user-attachments/assets/0bc1ae27-2226-4133-93b5-eeabe7519a86" />

2. Under **Use Cases**, select **Connect with customers through WhatsApp**.

<img width="100%" height="100%" alt="2026-07-01_12-27_1" src="https://github.com/user-attachments/assets/57692e50-b5a4-4ab4-8f0f-7b94c88208dd" />

3. Under the **Business** tab, link the app to the correct Business Portfolio — your own if you're managing the client's account directly, or the client's portfolio you were invited into (Phase 0) for foreign clients. If you have a brand-new account with no portfolio at all, click **Create a Business Portfolio** and follow the instructions.

<img width="100%" height="100%" alt="image" src="https://github.com/user-attachments/assets/da743989-ccc6-4057-a362-8a2036309a8a" />

4. Skip the **Requirements** tab and preview the details before submitting.

5. Click **Create App**. You will be redirected to the Apps section.

<img width="100%" height="100%" alt="image" src="https://github.com/user-attachments/assets/dee9853f-5d1a-4a9b-a2b6-c192712f7b2f" />

<img width="100%" height="100%" alt="image" src="https://github.com/user-attachments/assets/f3f1a3fa-eec3-4433-bf9a-26f10bad9741" />

6. After creating your app with the WhatsApp use case, you will be redirected to **Customize Use Case → Connect on WhatsApp → Quickstart** in the dashboard.

---

### Phase 3: API Setup

1. If you are not redirected to the **Quickstart** page, follow the steps shown in the image below.

<img width="100%" height="100%" alt="image" src="https://github.com/user-attachments/assets/4fabd204-cd2d-4acc-b85f-c87b730ad378" />

2. Click **Generate Access Token** to generate a temporary access token for sending a test message.

<img width="100%" height="100%" alt="image" src="https://github.com/user-attachments/assets/f77cde53-852f-47f4-a4b5-353c62c49448" />

3. Select a **From Phone Number** (the test phone number provided by Meta).

4. Add a **To Phone Number** that will receive the test message.

5. Click the **Send Message** button to send your first message.

   Make sure to save both your **Test Phone Number ID** and **Test WhatsApp Business Account ID (WABA ID)**, as they will be required later.

---

### Phase 4: Webhook Configuration

1. Go to the **Configuration** tab next to **API Setup**.

2. Create a webhook endpoint on your ERPNext site and configure the webhook URL as shown in the image below, along with a verify token.

   Use the following webhook URL, replacing `yoursite.com` with your actual ERPNext site:

   `https://yoursite.com/api/method/frappe_whatsapp.utils.webhook.webhook`

<img width="100%" height="100%" alt="image" src="https://github.com/user-attachments/assets/35f76e1e-f0f1-4699-bf40-157159c269b8" />

3. Click **Verify and Save**. If the webhook is verified successfully, the available fields for subscription will appear, as shown in the image above under **Webhook Fields**.

4. Subscribe to the following webhook fields:
   - `messages`
   - `message_template_status_update`
   - `business_status_update`
   - `messaging_handovers`

---

### Phase 5: Create a WhatsApp Account in Meta Using a Permanent Number, Create a System User, and Generate a Permanent Access Token

1. Go to the **Meta Business Suite**.

   https://business.facebook.com/latest/settings/business_info

2. Inside **Business Settings**, go to **Accounts → WhatsApp Accounts** and add a new WhatsApp Business Account.

   Follow the instructions to create a new WhatsApp Account using the permanent number (the number from which messages will be sent to customers).

<img width="100%" height="100%" alt="image" src="https://github.com/user-attachments/assets/fe438acd-d09f-466a-a523-aaf5205a8acf" />

- The OTP/verification call/code goes to the client's own phone — coordinate this step live with the client.
- Set the **WhatsApp display name** so it reflects the client's brand — this goes through a separate Meta review.
- Once created, you can see your newly created WhatsApp account listed beside the test WhatsApp account.

Now we will create the system user and token.

3. Inside **Business Settings**, go to **Users → System Users** and add a new System User with the **Admin** role.

4. Enter the System User name and select **Admin** as the role.

<img width="100%" height="100%" alt="image" src="https://github.com/user-attachments/assets/04bd552b-f145-43c1-9451-9db36532bb53" />

5. Click **Assign Assets** and grant permissions to both the WhatsApp Account and the Meta App.

<img width="100%" height="100%" alt="image" src="https://github.com/user-attachments/assets/3fc07af9-419f-4a63-9caa-b0d59517a92e" />

6. Your System User screen will now look like the image below. Click **Generate Token** and grant **Full Access** to all three assets.

<img width="100%" height="100%" alt="image" src="https://github.com/user-attachments/assets/11898705-6d5d-45bd-a6e2-c7c633b5def9" />

> **NOTE:** Copy this API token securely — it will be used for sending messages.

---

### Phase 6: Business Verification

1. Go to the **Security Centre**.

   https://business.facebook.com/latest/settings/security_center

2. Under **Business Verification**, you will see **Eligible for Verification**.

<img width="100%" height="100%" alt="image" src="https://github.com/user-attachments/assets/99b1a9a7-4358-4067-912e-7c856da19403" />

3. Click **Start Verification** and enter business details that **exactly match** the proof document:
   - **Indian client:** name + address matching the GST certificate.
   - **Foreign client:** name + address matching the CR (Commercial Registration); the VAT certificate can be uploaded as a supplement if Meta asks for it.

   Once you fill up all the details, Meta will show you a pre-fetched list of businesses, and you have to select your business from the list. If your business is not in the list, select **My business isn't listed**, and Meta will then ask you to upload your business documents to verify your business.

4. Follow the instructions and submit the required information.
   - Indian accounts typically verify within a day.
   - Foreign accounts typically take a few business hours to a few days.

---

### Phase 7: Payment Method

1. Go back to **WhatsApp Accounts** and select the permanent WhatsApp account.

2. Scroll down to find **Payment Settings**.

<img width="100%" height="100%" alt="image" src="https://github.com/user-attachments/assets/0bd372c3-8258-4174-ac40-067466ae8292" />

3. Add a Debit/Credit Card and follow the instructions to add the payment method. Use the client's local card (e.g. an Indian card for an Indian account, a Saudi card for a KSA account) so the billing currency matches — confirm the currency shown (INR, SAR, etc.) is correct before saving.

---

### Phase 8: Message Template Creation

1. Go to **WhatsApp Manager → Message Templates**.

2. Click **Create Template**.

<img width="100%" height="100%" alt="image" src="https://github.com/user-attachments/assets/8ef3abe5-2f63-4b21-9a1f-39654c837136" />

3. Select the relevant category based on your message — the category is now a cost lever for per-conversation pricing, not just a label, so pick carefully.

<img width="100%" height="100%" alt="image" src="https://github.com/user-attachments/assets/1e4da17c-1b82-44c9-97b6-00aa45215484" />

4. Enter the template name and message in the **Body** section, as shown in the image. Use `{{1}}` for dynamic variable values. For a non-English-speaking audience (e.g. Saudi Arabia), consider creating the template in the local language (Arabic) in addition to or instead of English.

<img width="100%" height="100%" alt="image" src="https://github.com/user-attachments/assets/e8375130-4184-4c5c-851e-27cc79c68c85" />

5. Click **Submit for Review**. Your template will be accepted or rejected by Meta within 1–2 days.

---

### Phase 9: Mobile Number Status Verification & Switch App to Live Mode

1. Check the status of the permanent mobile number. It should show **Connected**.

2. If it shows **Pending**, register it manually with Meta by calling the following API — this also sets the two-step verification PIN for the number:

```bash
curl 'https://graph.facebook.com/v25.0/<PHONE_NO_ID>/register' \
-H 'Content-Type: application/json' \
-H 'Authorization: Bearer <API TOKEN>' \
-d '
{
  "messaging_product": "whatsapp",
  "pin": "<PIN>"
}'
```

3. Go to the app section and open the created app. In the sidebar, click **Publish options** → add a **Privacy Policy URL** → **Publish** the app. This switches the app to **Live Mode** for production use.

---

### Phase 10: Data Collected During These Steps

After completing all the above steps, you will have the following information (same fields regardless of country):

| Field                      | Description                                            |
| -------------------------- | ------------------------------------------------------ |
| **URL**                    | `https://graph.facebook.com/` (Common)                 |
| **Version**                | `v25.0` (Varies as per app)                            |
| **Webhook Verify Token**   | Created during the Webhook Configuration step          |
| **Test Phone ID**          | Available in the **API Setup** step                    |
| **Main Phone ID**          | Available after **Phone Number Registration**          |
| **App ID**                 | Available after creating the Meta App                  |
| **Business ID / WABA ID**  | Available in the **Permanent Phone Setup** step        |
| **Permanent Access Token** | Generated during the **System User** step              |
| **Temporary Test Token**   | Generated during the **API Setup** (Test Message) step |

### Example Values

- **URL:** `https://graph.facebook.com/`
- **Version:** `v25.0`
- **Webhook Verify Token:** `****`
- **Test Phone ID:** `115701********99`
- **Main Phone ID:** `1215*********373`
- **App ID:** `1538****************71`
- **Business ID / WABA ID:** `<YOUR_WABA_ID>`
- **Permanent Access Token:** `<YOUR_PERMANENT_ACCESS_TOKEN>`
- **Temporary Test Token:** `<YOUR_TEST_ACCESS_TOKEN>`

---

### 11. Configure WhatsApp Account

Install [Frappe Whatsapp](https://github.com/shridarpatil/frappe_whatsapp) in ERPNext.

Go to **WhatsApp Account** in Frappe and enter the required credentials:

- **Account Name**
- **Access Token** (permanent token from Phase 5, not the test token)
- **Phone Number ID** (main phone ID, post-registration, not the test ID)
- **Business Account ID**
- **App ID**
- **Webhook Verify Token**

<img width="100%" height="100%" alt="image" src="https://github.com/user-attachments/assets/c8cbc506-7731-430b-9075-23f9849eb929" />

### 12. Template Synchronization

Go to **Whatsapp Template** and click **Sync From Meta** to fetch all the templates created in Meta into ERPNext.

<img width="100%" height="100%" alt="image" src="https://github.com/user-attachments/assets/53ec078d-0cd7-4845-bf5e-13aa57e073dc" />

### 13. Setup Notification

Go to **Whatsapp Notification** and create a new notification as shown in the image below.

<img width="100%" height="100%" alt="image" src="https://github.com/user-attachments/assets/d3062e22-4be8-402f-b5c5-4defca4b7bdb" />

---

### Points to Consider When Sending Template Messages

- Avoid sending a large number of template messages to a recipient without receiving or waiting for a response.
- Sending excessive outbound template messages without user engagement may cause Meta to temporarily restrict or limit messaging to that recipient as an anti-spam measure.
