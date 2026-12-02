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

<img width="1447" height="736" alt="image" src="https://github.com/user-attachments/assets/b9cbd002-69eb-4ef7-8827-603b09093a08" />

### Step 3: Check Block Public Access
1. Open the S3 bucket.
2. Select **Permissions**.
3. Locate **Block public access (bucket settings)**.
4. Check **Block all public access**.

**Record:**
* **ON** → Secure configuration
* **OFF** → Potential public-access risk

**Screenshot: Block Public Access settings.**


<img width="1456" height="735" alt="image" src="https://github.com/user-attachments/assets/575176fa-42ab-4ebb-bb4a-0530ab0fc47c" />

### Step 4: Check Bucket Versioning
1. Select the **Properties** tab.
2. Locate **Bucket Versioning**.
3. Record whether it is:
   * Enabled
   * Disabled

**Security purpose:** Versioning helps recover previous versions of objects after accidental deletion or modification.

**Screenshot: Bucket Versioning.**
<img width="1535" height="780" alt="image" src="https://github.com/user-attachments/assets/6ae729c4-e2d0-450d-b861-abe5c53bb9a5" />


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

<img width="1535" height="779" alt="image" src="https://github.com/user-attachments/assets/c871be88-31e1-497a-8adf-28df790f97fc" />

### Step 6: Check Bucket Policy
1. Select **Permissions**.
2. Locate **Bucket policy**.
3. Check whether a bucket policy exists.

**Record:**
* Policy exists
* No policy

> **Note:** A missing bucket policy is not automatically a vulnerability. Access may be controlled through IAM and other AWS security mechanisms.

**Screenshot: Bucket Policy section.**

<img width="1535" height="782" alt="image" src="https://github.com/user-attachments/assets/35d6be05-3fad-4bdf-8383-9c309c365b43" />

### Step 7: Check Object Ownership and ACL
1. In **Permissions**, locate **Object Ownership**.
2. Record the current configuration.

**A common secure configuration is:** `Bucket owner enforced`

This means:
* ACLs are disabled.
* Objects are owned by the bucket owner.
* Access is controlled using policies.

**Screenshot: Object Ownership.**
<img width="1535" height="782" alt="image" src="https://github.com/user-attachments/assets/35d6be05-3fad-4bdf-8383-9c309c365b43" />


### Step 8: Check Server Access Logging
1. Go to **Properties**.
2. Locate **Server access logging**.
3. Record whether it is:
   * Enabled
   * Disabled

**Security purpose:** Logging helps investigate suspicious or unauthorized access to the bucket.

**Screenshot: Server Access Logging.**

<img width="1535" height="782" alt="image" src="https://github.com/user-attachments/assets/af288a12-717c-4f31-baa2-e2302e2d6106" />


---

## PART B — SCREENSHOTS TO SUBMIT

### AWS S3
Students should capture:

**1. S3 Bucket overview**
<img width="1447" height="736" alt="image" src="https://github.com/user-attachments/assets/b9cbd002-69eb-4ef7-8827-603b09093a08" />


**2. Block Public Access**
<img width="1456" height="735" alt="image" src="https://github.com/user-attachments/assets/575176fa-42ab-4ebb-bb4a-0530ab0fc47c" />


**3. Bucket Versioning**
<img width="1535" height="780" alt="image" src="https://github.com/user-attachments/assets/6ae729c4-e2d0-450d-b861-abe5c53bb9a5" />


**4. Default Encryption**
<img width="1535" height="779" alt="image" src="https://github.com/user-attachments/assets/c871be88-31e1-497a-8adf-28df790f97fc" />


**5. Bucket Policy**
<img width="1535" height="782" alt="image" src="https://github.com/user-attachments/assets/35d6be05-3fad-4bdf-8383-9c309c365b43" />



**6. Object Ownership / ACL**
<img width="1535" height="782" alt="image" src="https://github.com/user-attachments/assets/35d6be05-3fad-4bdf-8383-9c309c365b43" />


**7. Server Access Logging**
<img width="1535" height="782" alt="image" src="https://github.com/user-attachments/assets/af288a12-717c-4f31-baa2-e2302e2d6106" />

---

## RESULT
The storage assets in AWS S3 and Microsoft Azure Blob Storage were identified and analyzed. Various security configurations, vulnerabilities, threats, likelihood, and impacts were evaluated. Risk scores were calculated using the Likelihood × Impact method, and appropriate security mitigation measures were recommended.
