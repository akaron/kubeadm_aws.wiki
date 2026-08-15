just some personal notes irrelevant to this repo

---

# Guide: Setting Up and Using GitHub Copilot Custom Instructions

This guide explains how to create and use a local `.github/copilot-instructions.md` file to automatically enforce corporate DevSecOps compliance rules directly inside VS Code.

---

## Part 1: How to Create the Instructions File

### Step 1: Create the Folder and File
1. Open your workspace folder in VS Code.
2. Create a new directory at the root level named `.github`.
3. Inside the `.github` folder, create a file named `copilot-instructions.md`.

### Step 2: Paste the Rule Template
Copy and paste the exact text block below into your newly created `copilot-instructions.md` file:

```markdown
# Corporate DevSecOps Rules for tfvars Validation

## Context & Scope
- We use a closed-source GCP Terraform wrapper module.
- Users ONLY configure and edit the `terraform.tfvars` file.
- Generate all code outputs strictly as key-value pairs for `terraform.tfvars`.

## Rule 1: Google Cloud SQL Encryption (Mandatory)
- Every database must use Customer Managed Encryption Keys (CMEK).
- Always include the encryption key variable (e.g., `database_kms_key_name`).
- Do not leave this field blank if a database instance is defined.

## Rule 2: Firewall Rule Naming Length Constraint
- Automated pipeline prefixes add more than 20 characters to firewall rules.
- User-defined firewall rule names **MUST NOT exceed 30 characters**.
- Count characters and reject names longer than 30 characters (e.g., use `allow-gke-to-sql`).
```

### Step 3: Enable the VS Code Setting
1. Open VS Code Settings (`Ctrl + ,` on Windows or `Cmd + ,` on Mac).
2. Search for `instruction files`.
3. Ensure that **Github > Copilot > Chat > Code Generation: Use Instruction Files** is **enabled/checked**.

### Step 4: Hide from Git (Optional)
If you do not want to commit this configuration file to your shared company repository, add its path to your private Git exclude file instead of `.gitignore`:
```bash
echo ".github/copilot-instructions.md" >> .git/info/exclude
```

---

## Part 2: How to Use It in Your Daily Workflow

Once the file is saved, GitHub Copilot reads it automatically in the background. You do not need to upload or import anything.

### Method 1: Real-Time Autocomplete (Inline Ghost Text)
As you type or write comments inside your `terraform.tfvars` file, Copilot proactively generates code that already adheres to your security rules.

* **How to use it:** 
  1. Open your `terraform.tfvars` file.
  2. Type a comment telling Copilot what you want to build and press **Enter**:
     ```hcl
     # Create configuration for a new database instance and its firewall rule
     ```
  3. Pause for a second. Copilot will generate grey "ghost text." 
  4. Press **Tab** to accept it.
* **Result:** Copilot automatically appends the mandatory `database_kms_key_name` parameter and shortens the firewall name to under 30 characters without being explicitly asked.

### Method 2: Inline Chat (Instant File Generation)
You can command Copilot to build a large chunk of configurations directly within the code editor.

* **How to use it:** 
  1. Click inside your empty `terraform.tfvars` file.
  2. Press **`Ctrl + I`** (Windows) or **`Cmd + I`** (Mac) to open the inline prompt box.
  3. Type your prompt: 
     > *"create a postgresql with version 17, create a GKE, create a firewall rule which allows to connect to the sql from GKE"*
  4. Press **Enter**, review the diff, and click **Accept**.
* **Result:** It automatically formats the output as `tfvars` key-value properties, applies the 30-character firewall constraint, and forces the inclusion of the database encryption configuration block.

### Method 3: The Copilot Chat Panel (Compliance Audits)
If you have copied an old template configuration and want to check if it violates your company standards, you can audit it in the side panel.

* **How to use it:**
  1. Open the **Copilot Chat View** in your left-hand utility bar (the chat bubble icon).
  2. Type a prompt referencing your active variables file:
     > *"Review my #file:terraform.tfvars against our markdown instructions. Does it pass our corporate compliance rules?"*
  3. **Result:** Copilot will scan your variables, calculate string character lengths, check for missing encryption keys, and output a detailed compliance audit checklist.
