# **Infrastructure as Code (IaC) Lab Using GitHub Copilot — Local VS Code Only**

A complete practical lab designed to use **GitHub Copilot** for building **IaC templates locally in VS Code**, without GitHub repositories, without running deployments, and without executing Terraform/Bicep/ARM commands.

---

# 🎯 **Lab Goals**

In this lab, you will learn:

* How to use GitHub Copilot to generate IaC templates
* How to write better prompts for IaC
* How to create Terraform, Bicep, and ARM examples locally
* How to refactor templates using Copilot assistance
* How to follow Copilot best practices

You will **NOT**:

* Create a GitHub repo
* Run Terraform / Bicep commands (`init`, `validate`, `apply`, etc.)
* Deploy infrastructure
* Configure GitHub Actions

This is a **safe, offline lab** focused only on **learning Copilot for IaC authoring**.

---

# 🧪 **Lab 1: Setup in VS Code (Local Only)**

## **Step 1 — Create a Local Folder**

Create a folder anywhere, such as:

```
C:/Labs/IaC-Copilot/
```

Open it in **VS Code**.

## **Step 2 — Ensure Copilot Is Enabled**

* GitHub Copilot extension installed
* GitHub Copilot Chat enabled
* (Optional) Workspace Indexing enabled

---

# 🧪 **Lab 2: Terraform Example 1 — Basic Resource Group**

## **Goal**

Generate a simple Terraform file for an Azure Resource Group.

### **File to Create**

Create a new file:

```
main.tf
```

### **Prompt to Use**

> "Generate a Terraform configuration to deploy an Azure Resource Group. Add variables for name and location, apply tags, and include outputs. Use best practices."

### **What to Observe**

* Does Copilot add variables?
* Does it structure the file properly?
* Does it follow Azure naming standards?

### **Follow-Up Prompt**

> "Refactor this Terraform file to improve readability and add comments explaining each block."

---

# 🧪 **Lab 3: Terraform Example 2 — Modular Storage Account**

## **Goal**

Use Copilot to generate a reusable Terraform **module**.

### **Create Folder Structure**

```
modules/storage/
  main.tf
  variables.tf
  outputs.tf
```

### **Prompt**

> "Create a Terraform module that deploys an Azure Storage Account with secure defaults, network rules, TLS enforcement, and redundancy as a parameter."

### **Follow-Up Refinement**

> "Improve the module by adding validation rules, naming conventions, and detailed comments."

---

# 🧪 **Lab 4: Bicep Example 1 — App Service Plan + Web App**

Create a file:

```
appservice.bicep
```

### **Prompt**

> "Generate a Bicep template that creates an App Service Plan and a Web App with parameters for name, SKU, and location. Ensure secure defaults and include outputs."

### **Follow-Up**

> "Split this file into two modules: one for the Plan and one for the Web App, then write a main.bicep that consumes both."

---

# 🧪 **Lab 5: Bicep Example 2 — VNet, Subnets, NSGs**

Create:

```
vnet.bicep
```

### **Prompt**

> "Generate a Bicep template that creates a VNet with three subnets (app, db, mgmt), each with NSGs. Apply deny-all inbound and allow SSH from my IP. Follow Azure best practices."

### **Follow-Up**

> "Add diagnostic settings and log analytics integration for the VNet and NSGs."

---

# 🧪 **Lab 6: ARM Template — Key Vault Example**

Create:

```
keyvault.json
```

### **Prompt**

> "Create an ARM template for Azure Key Vault with soft-delete enabled, purge protection enabled, RBAC mode, and parameterized access policies."

### **Follow-Up**

> "Convert this ARM template to Bicep using best practices."

---

# 🧠 **GitHub Copilot Best Practices for IaC Authoring**

### ✔ **Prompting Best Practices**

* Be specific: “Terraform module for Azure Storage Account with private endpoints and TLS 1.2.”
* Add context: “This is for a production workload; follow security best practices.”
* Request improvements: “Refactor for readability and add comments.”
* Ask for alternatives: “Rewrite this in Bicep.”

### ✔ **IaC Code Quality Best Practices**

* Use variables and parameters everywhere
* Use outputs consistently
* Keep modules reusable
* Use secure defaults (HTTPS-only, private endpoints, RBAC)
* Add naming conventions
* Add comments for clarity

### ✔ **Copilot Safety Best Practices**

* Never paste secrets
* Use `.copilotignore` to avoid exposing sensitive files
* Validate Copilot output manually

---

# 🏁 End of Lab

You have now completed the **Local IaC Authoring Lab with GitHub Copilot**.
Let me know if you want:

* A DevOps-only lab
* A combined PDF
* A version with code copy buttons
* More advanced IaC examples (AKS, Private Endpoints, Load Balancers, etc.)
