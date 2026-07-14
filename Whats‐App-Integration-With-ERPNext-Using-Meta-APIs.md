### Prerequisites

1. Facebook account or managed Meta account [Link](https://business.facebook.com/business/loginpage/?next=https%3A%2F%2Fdevelopers.facebook.com%2Fapps#)
2. WhatsApp number that is not active on either WhatsApp Business or WhatsApp Messenger
3. GST Certificate Of Client (Required At The Time Of Business Verification)
4. Debit/Credit Card (Required For Payment Method Setup)

Pricing Link Per Message: [Link](https://whatsappbusiness.com/products/platform-pricing/#rates)

---

### Phase 1: Create Meta Developer Account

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

3. Under the **Business** tab, if you have a new account, you won't have a Business Portfolio. Click **Create a Business Portfolio** and follow the instructions to create a new Business Portfolio. Once created, you will be able to see the newly created portfolio.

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

   Make sure to save both your **Test Phone Number ID** and **WhatsApp Business Account ID**, as they will be required later.

---

### Phase 4: Webhook Configuration

1. Go to the **Configuration** tab next to **API Setup**.

2. Create a webhook endpoint and configure the webhook URL as shown in the image below.

<img width="100%" height="100%" alt="image" src="https://github.com/user-attachments/assets/35f76e1e-f0f1-4699-bf40-157159c269b8" />

3. After configuring the webhook, click **Verify and Save**. If the webhook is verified successfully, the available fields for subscription will appear. These are shown in the image above under **Webhook Fields**.

4. Subscribe to the following webhook fields:

   - `business_status_update`
   - `message_template_status_update`
   - `messages`
   - `messaging_handovers`

---

### Phase 5: Create a WhatsApp Account in Meta Using a Permanent Number, Create a System User, and Generate a Permanent Access Token

1. Go to the **Meta Business Suite**.

   https://business.facebook.com/latest/settings/business_info

2. Inside **Business Settings**, go to **Accounts → WhatsApp Accounts** and add a new WhatsApp Business Account.

   Follow the instructions to create a new WhatsApp Account using your permanent number (the number from which you want to send messages to your clients/customers).

<img width="100%" height="100%" alt="image" src="https://github.com/user-attachments/assets/fe438acd-d09f-466a-a523-aaf5205a8acf" />

3. Inside **Business Settings**, go to **Users → System Users** and add a new System User with the **Admin** role.

4. Enter the System User name and select **Admin** as the role.

<img width="100%" height="100%" alt="image" src="https://github.com/user-attachments/assets/04bd552b-f145-43c1-9451-9db36532bb53" />

5. Click **Assign Assets** and grant permissions to both the WhatsApp Account and the Meta App.

<img width="100%" height="100%" alt="image" src="https://github.com/user-attachments/assets/3fc07af9-419f-4a63-9caa-b0d59517a92e" />

6. Your System User screen will now look like the image below. Click **Generate Token** and grant **Full Access** to all three assets.

<img width="100%" height="100%" alt="image" src="https://github.com/user-attachments/assets/11898705-6d5d-45bd-a6e2-c7c633b5def9" />

> **NOTE:** Copy this API token, as it will be used for sending messages.

---

### Phase 6: Business Verification

1. Go to the **Security Centre**.

   https://business.facebook.com/latest/settings/security_center

2. Under **Business Verification**, you will see **Eligible for Verification**.

<img width="100%" height="100%" alt="image" src="https://github.com/user-attachments/assets/99b1a9a7-4358-4067-912e-7c856da19403" />

3. Click **Start Verification** and enter your business details. Meta will collect the information based on the details you provide and then ask you to select the address that matches your GST certificate.

4. Follow the instructions and submit the required information. Your business account will typically be verified within one day.

---

### Phase 7: Payment Method

1. Go back to **WhatsApp Accounts** and select your permanent WhatsApp account.

2. Scroll down to find **Payment Settings**.

<img width="100%" height="100%" alt="image" src="https://github.com/user-attachments/assets/0bd372c3-8258-4174-ac40-067466ae8292" />

3. Add a Debit/Credit Card and follow the instructions to successfully add your payment method.

---

### Phase 8: Message Template Creation

1. Go to **WhatsApp Manager → Message Templates**.

2. Click **Create Template**.

<img width="100%" height="100%" alt="image" src="https://github.com/user-attachments/assets/8ef3abe5-2f63-4b21-9a1f-39654c837136" />

3. Select the relevant category based on your message.

<img width="100%" height="100%" alt="image" src="https://github.com/user-attachments/assets/1e4da17c-1b82-44c9-97b6-00aa45215484" />

4. Enter the template name and message in the **Body** section, as shown in the image. Use `{{1}}` for dynamic variable values.

<img width="100%" height="100%" alt="image" src="https://github.com/user-attachments/assets/e8375130-4184-4c5c-851e-27cc79c68c85" />

5. Click **Submit for Review**. Your template will be accepted or rejected by Meta within 1–2 days.

---

### Phase 9: Mobile Number Status Verification & Swith App to Live Mode

1. Check the status of your permanent mobile number. It should show **Connected**.

2. If it shows **Pending**, you need to manually register your number with Meta by calling the following API:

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

Go to your app section and click on created app. Now you can see publish options in sidebar. Click it > Add Privacy Policy Link & Publish the app. By doing this your app will be switched to Live Mode and can be used for production use.

---

### Phase 10: Data Collected During These Steps

After completing all the above steps, you will have the following information:

| Field | Description |
|--------|-------------|
| **URL** | `https://graph.facebook.com/` (Common) |
| **Version** | `v25.0` (Varies as per app) |
| **Webhook Verify Token** | Created during the Webhook Configuration step |
| **Test Phone ID** | Available in the **API Setup** step |
| **Main Phone ID** | Available after **Phone Number Registration** |
| **App ID** | Available after creating the Meta App |
| **Business ID / WABA ID** | Available in the **API Setup** step |
| **Permanent Access Token** | Generated during the **System User** step |
| **Temporary Test Token** | Generated during the **API Setup** (Test Message) step |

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

Install [Frappe Whatsapp](https://github.com/shridarpatil/frappe_whatsapp) in ERPNext

Go to **WhatsApp Account** in Frappe and enter the required credentials:

- **Account Name**
- **Access Token**
- **Phone Number ID**
- **Business Account ID**
- **App ID**
- **Webhook Verify Token**

<img width="100%" height="100%" alt="image" src="https://github.com/user-attachments/assets/c8cbc506-7731-430b-9075-23f9849eb929" />

### 12. Template Syncronization

Go to **Whatsapp Template** and Click on Sync From Meta to fetch all the template you created in Meta in ERPNext

<img width="100%" height="100%" alt="image" src="https://github.com/user-attachments/assets/53ec078d-0cd7-4845-bf5e-13aa57e073dc" />

### 13. Setup Notification

Go to **Whatsapp Notification** and Create New Notification as shown in below image

<img width="100%" height="100%" alt="image" src="https://github.com/user-attachments/assets/d3062e22-4be8-402f-b5c5-4defca4b7bdb" />

---

### Points to Consider When Sending Template Messages

- Avoid sending a large number of template messages to a recipient without receiving or waiting for a response.
- Sending excessive outbound template messages without user engagement may cause Meta to temporarily restrict or limit messaging to that recipient as an anti-spam measure
