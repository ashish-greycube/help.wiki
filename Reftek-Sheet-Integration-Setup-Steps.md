## Google Console Steps For Authorization
1. Go to this site and create Project
<img width="1740" height="586" alt="image" src="https://github.com/user-attachments/assets/8176f805-72a2-4472-a2cc-b12cdbb37fce" />
<img width="1919" height="964" alt="image" src="https://github.com/user-attachments/assets/95cbb2da-d8bc-4d4f-b858-f452ae6e1232" />

2. Now go to Google Auth Platform and create Project.
<img width="1270" height="902" alt="image" src="https://github.com/user-attachments/assets/3913817b-8df6-4120-a660-24df94dedd29" />

3. Create Credentials Using OAuth Client IDs:
* Go to Client as shown in image and click on create client
<img width="1914" height="967" alt="image" src="https://github.com/user-attachments/assets/0442e7f7-7093-4d06-99b2-e50c8e0f16ab" />

After save copy client id and secret as this is required in further steps.

4. Give Access Of App to any user (email id )
<img width="1910" height="926" alt="image" src="https://github.com/user-attachments/assets/bbc2d5d6-56bc-42c7-8bdf-ca425fe0cbc3" />

5. Enable Google APIs
* Search for API & Services.
* Go to Enabled API & services.
* Click on Enable and Enable Below 2 API
<img width="1918" height="964" alt="image" src="https://github.com/user-attachments/assets/516a77c1-0861-40f1-8da0-16e9f25569e0" />

6. Go to ERPNext and complete **Google Settings**
<img width="1252" height="786" alt="image" src="https://github.com/user-attachments/assets/c23ff4a4-9bf0-40d1-b950-af34aa3f27c0" />

7. Setup Google Drive in ERPNext 
<img width="1288" height="548" alt="image" src="https://github.com/user-attachments/assets/7cfa232d-e86f-40e8-894e-d8fa15e07b6d" />


## Google Service API Configuration For Formation
1. Go to API & Services and Create Service Key
<img width="1270" height="470" alt="image" src="https://github.com/user-attachments/assets/d4919eda-93de-4523-ae52-743fef4ef23e" />

<img width="1102" height="585" alt="image" src="https://github.com/user-attachments/assets/4cbe5cf9-09a8-46c0-9537-60fe235510ee" />

Skip Optional Details and Hit Save

2. Click Manage Service Accounts.
<img width="1910" height="927" alt="image" src="https://github.com/user-attachments/assets/89e68b82-c6f5-4501-93e5-ab426a4893ca" />

3. Click On Manage Keys
<img width="1670" height="672" alt="image" src="https://github.com/user-attachments/assets/da6b8838-ec92-4ffe-b656-a114f75c2c9c" />

4. Click on Add Key and Select New and Type JSON
<img width="1545" height="689" alt="image" src="https://github.com/user-attachments/assets/ff12ca98-f114-495e-b063-36b105c6bb24" />

After click on create it will download a json file.

5. Open JSON file that will looks like below.
<img width="922" height="545" alt="image" src="https://github.com/user-attachments/assets/293dfbe4-b374-471d-95e2-1e3ca1b552fc" />

6. Copy this JSON and Paste Into ERPNext Doctype **"Google Spreadsheet Account"**
<img width="1413" height="648" alt="image" src="https://github.com/user-attachments/assets/e6677b04-358e-4eb4-a769-7439336fa80b" />








