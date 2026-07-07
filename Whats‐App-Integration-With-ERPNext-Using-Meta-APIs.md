### Prerequisites
1. Facebook account or managed Meta account
2. WhatsApp number not active on either WhatsApp Businees or WhatsApp Messenger
---

### Phase 1: Create Meta Developer Account

1. Go to the official Meta Developers portal:

   * [Meta for Developers](https://developers.facebook.com)

2. Click **Get Started**

3. Verify your account

   * Mobile number
   * Email
   * Enable Two-Factor Authentication (mandatory)

4. Accept Developer Terms & Complete Registration

---

### Phase 2: Create Meta App 

Inside Developer Dashboard

**My Apps → Create App** 

[Link to App Dashboard](https://developers.facebook.com/apps)

1. Give the App Name & Contact Email.
<img width="100%" height="100%" alt="image" src="https://github.com/user-attachments/assets/0bc1ae27-2226-4133-93b5-eeabe7519a86" />

2. In Use Cases, Select Connect with customers through Whatsapp.
<img width="100%" height="100%" alt="2026-07-01_12-27_1" src="https://github.com/user-attachments/assets/57692e50-b5a4-4ab4-8f0f-7b94c88208dd" />

3. In Business Tab, If you have new account then you don't have a business portfolio. Click on "Create a buiness portfolio" & Follow the instruction to create new business portfolio. Once created you can see the created portfolio.
<img width="100%" height="100%" alt="image" src="https://github.com/user-attachments/assets/da743989-ccc6-4057-a362-8a2036309a8a" />

4. Skip the requirements tab & Preview the details before submit.

5. Click on Create App. Now you will be redirected to apps section.
<img width="100%" height="100%" alt="image" src="https://github.com/user-attachments/assets/dee9853f-5d1a-4a9b-a2b6-c192712f7b2f" />
<img width="100%" height="100%" alt="image" src="https://github.com/user-attachments/assets/f3f1a3fa-eec3-4433-bf9a-26f10bad9741" />

6. After creating your app with the WhatsApp use case you are redirected to the Customize use case > Connect on WhatsApp > Quickstart page in the dashboard.
---

### Phase 3: API Setup
1. If you are not redirected to Quickstart Page, you can follow the below steps shown in image.
<img width="100%" height="100%" alt="image" src="https://github.com/user-attachments/assets/4fabd204-cd2d-4acc-b85f-c87b730ad378" />

2. Click Generate access token to generate a temporary access token to send a test message.
<img width="100%" height="100%" alt="image" src="https://github.com/user-attachments/assets/f77cde53-852f-47f4-a4b5-353c62c49448" />

3. Select a From phone number (Test Phone no given by Meta).

4. Add a To phone number that will receive the test message.

5. Click the Send message button to send your first message. Make sure to retain both your test phone number ID and WhatsApp Business account ID for later use.

---

### Phase 4: Webhook Configuration

1. Go the configuration tab next to the API Setup

2. Create a webhook endpoint and configured the URL of webhook as shown in below image.
<img width="100%" height="100%" alt="image" src="https://github.com/user-attachments/assets/35f76e1e-f0f1-4699-bf40-157159c269b8" />

3. After configuring webhook click on *Verify and Save*. If webhook verified successfully it will open the available fields to subscribe. Can see in above image *Webhook Fields*

4. Subscribe to `business_status_update`, `message_template_status_update`, `messages` & `messaging_handovers

---

### Phase 5. Create a Whatsapp Account in Meta Using Permanent Number, System User & Generate a permanent access token

1. Go to the [Meta Business Suite](https://business.facebook.com/latest/settings/business_info)

2. Inside Business Info, Go to Accounts > Whatsapp Accounts & Add a new Whatsapp Business Account. Follow the instruction and Create new Whatsapp Account with your Permanent Number(Number From Which You Want to Send Messages To Client/Customers).

<img width="100%" height="100%" alt="image" src="https://github.com/user-attachments/assets/fe438acd-d09f-466a-a523-aaf5205a8acf" />

3. Inside Business Info, Go to Users > System Users & Add a System User with Admin Role.

4. Give System User Name & Select Role as Admin.

<img width="100%" height="100%" alt="image" src="https://github.com/user-attachments/assets/04bd552b-f145-43c1-9451-9db36532bb53" />

5. Click on Assign Assets & Give Permission to Both Whatsapp Account & Meta App.

<img width="100%" height="100%" alt="image" src="https://github.com/user-attachments/assets/3fc07af9-419f-4a63-9caa-b0d59517a92e" />

6. Now your system user screen will look as below. Click on Generate Token & Give Full Access to all 3 Assets.
<img width="100%" height="100%" alt="image" src="https://github.com/user-attachments/assets/11898705-6d5d-45bd-a6e2-c7c633b5def9" />


> NOTE: Copy this API Token as it will be used for sending messages.

---

### 6. Business Verification

1. Go to [Security Centre](https://business.facebook.com/latest/settings/security_center?)

2. You will find Business Verification, Eligible for verification
<img width="100%" height="100%" alt="image" src="https://github.com/user-attachments/assets/99b1a9a7-4358-4067-912e-7c856da19403" />
