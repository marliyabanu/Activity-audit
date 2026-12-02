# EXPERIMENT 4: ASSET-ORIENTED RISK ASSESSMENT OF STORAGE ASSETS IN AWS AND AZURE

## Objective
To identify storage assets in AWS S3 and Microsoft Azure Blob Storage, identify possible vulnerabilities and threats, and assess their likelihood, impact, and risk level.

---

## 1. Software / Cloud Services Required
* AWS Account
* Microsoft Azure Account
* Web Browser
* Internet Connection

### Cloud Services Used

| Cloud Platform | Storage Service |
| :--- | :--- |
| AWS | Amazon S3 |
| Microsoft Azure | Azure Blob Storage |

---

## PART A — AWS S3 STORAGE ASSESSMENT

### Step 1: Login to AWS
1. Open the AWS Management Console.
2. Sign in using your AWS account.
3. Search for **S3**.
4. Select **Amazon S3**.

<img width="1535" height="789" alt="AWS Management Console S3 Search" src="https://github.com/user-attachments/assets/b610b2e5-daf1-413d-868d-68191d06f6da" />

### Step 2: Select the S3 Bucket
1. Click **Buckets**.
2. Select the S3 bucket created in the previous experiment.
3. Record:
   * Bucket name
   * AWS Region
   * Number/type of objects

**Screenshot: S3 bucket overview.**

<img width="749" height="381" alt="S3 bucket overview" src="https://github.com/user-attachments/assets/1272530c-78c8-4dc8-b8df-d3654378f239" />

### Step 3: Check Block Public Access
1. Open the S3 bucket.
2. Select **Permissions**.
3. Locate **Block public access (bucket settings)**.
4. Check **Block all public access**.

**Record:**
* **ON** → Secure configuration
* **OFF** → Potential public-access risk

**Screenshot: Block Public Access settings.**
<img width="1447" height="736" alt="image" src="https://github.com/user-attachments/assets/b9cbd002-69eb-4ef7-8827-603b09093a08" />

<img width="749" height="378" alt="Block Public Access settings" src="https://github.com/user-attachments/assets/44f8ad39-85ab-4e09-b80b-91bce753ccd0" />

### Step 4: Check Bucket Versioning
1. Select the **Properties** tab.
2. Locate **Bucket Versioning**.
3. Record whether it is:
   * Enabled
   * Disabled

**Security purpose:** Versioning helps recover previous versions of objects after accidental deletion or modification.

**Screenshot: Bucket Versioning.**

<img width="749" height="310" alt="Bucket Versioning" src="https://github.com/user-attachments/assets/2c859c03-5216-4077-93ab-fefbd8457359" />

### Step 5: Check Default Encryption
1. Stay in the **Properties** tab.
2. Locate **Default encryption**.
3. Record the encryption type.

**Possible configurations include:**
* SSE-S3
* SSE-KMS
* DSSE-KMS

**Security purpose:** Encryption protects stored data from unauthorized disclosure.

**Screenshot: Default Encryption.**

<img width="747" height="380" alt="Default Encryption" src="https://github.com/user-attachments/assets/21f10eb7-466f-4697-83fc-058eb8d899b5" />

### Step 6: Check Bucket Policy
1. Select **Permissions**.
2. Locate **Bucket policy**.
3. Check whether a bucket policy exists.

**Record:**
* Policy exists
* No policy

> **Note:** A missing bucket policy is not automatically a vulnerability. Access may be controlled through IAM and other AWS security mechanisms.

**Screenshot: Bucket Policy section.**

<img width="749" height="380" alt="Bucket Policy section" src="https://github.com/user-attachments/assets/280ad0c9-b657-4130-a94f-cfcc4724809d" />

### Step 7: Check Object Ownership and ACL
1. In **Permissions**, locate **Object Ownership**.
2. Record the current configuration.

**A common secure configuration is:** `Bucket owner enforced`

This means:
* ACLs are disabled.
* Objects are owned by the bucket owner.
* Access is controlled using policies.

**Screenshot: Object Ownership.**

<img width="749" height="245" alt="Object Ownership" src="https://github.com/user-attachments/assets/d6e93bec-ebc2-4906-aba1-88e75a5480de" />

### Step 8: Check Server Access Logging
1. Go to **Properties**.
2. Locate **Server access logging**.
3. Record whether it is:
   * Enabled
   * Disabled

**Security purpose:** Logging helps investigate suspicious or unauthorized access to the bucket.

**Screenshot: Server Access Logging.**

<img width="749" height="383" alt="Server Access Logging" src="https://github.com/user-attachments/assets/f3aac22e-3f8f-4f6c-957c-99938e46cecb" />

---

## PART B — SCREENSHOTS TO SUBMIT

### AWS S3
Students should capture:

**1. S3 Bucket overview**
<img width="749" height="381" alt="S3 Bucket overview" src="https://github.com/user-attachments/assets/1272530c-78c8-4dc8-b8df-d3654378f239" />

**2. Block Public Access**
<img width="749" height="378" alt="Block Public Access" src="https://github.com/user-attachments/assets/44f8ad39-85ab-4e09-b80b-91bce753ccd0" />

**3. Bucket Versioning**
<img width="749" height="310" alt="Bucket Versioning" src="https://github.com/user-attachments/assets/2c859c03-5216-4077-93ab-fefbd8457359" />

**4. Default Encryption**
<img width="747" height="380" alt="Default Encryption" src="https://github.com/user-attachments/assets/21f10eb7-466f-4697-83fc-058eb8d899b5" />

**5. Bucket Policy**
<img width="749" height="380" alt="Bucket Policy" src="https://github.com/user-attachments/assets/280ad0c9-b657-4130-a94f-cfcc4724809d" />

**6. Object Ownership / ACL**
<img width="749" height="245" alt="Object Ownership / ACL" src="https://github.com/user-attachments/assets/d6e93bec-ebc2-4906-aba1-88e75a5480de" />

**7. Server Access Logging**
<img width="749" height="383" alt="Server Access Logging" src="https://github.com/user-attachments/assets/f3aac22e-3f8f-4f6c-957c-99938e46cecb" />

---

## RESULT
The storage assets in AWS S3 and Microsoft Azure Blob Storage were identified and analyzed. Various security configurations, vulnerabilities, threats, likelihood, and impacts were evaluated. Risk scores were calculated using the Likelihood × Impact method, and appropriate security mitigation measures were recommended.
