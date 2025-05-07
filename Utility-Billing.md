# I. 🔌 **Utility Billing**

### 🧩 **Main Functionalities**

### 🔌 **Utility Billing**

- 💬 Service Request Management
- 📏 Meter Reading
- 💰 Tariff Management
- 🧾 Bulk Billing (Mass Billing)

## 🔍 **Key Features**

### 🧾 **1. Utility Billing**

🛠️ 1.1 [Utility Billing Setting](./Utility-Billing-Settings)
Configure utility preferences in the **Utility Settings** doctype.

**Key Fields:**

- 🔄 **Sales Order / Invoice / Stock Entry Creation State** — Choose "Draft" or "Submitted"
- 📦 **Merge Sales Orders** — One invoice per customer across multiple orders

[![Utility Billing Settings](https://img.shields.io/badge/👉_Explore_Utility_Billing_Settings-6f42c1?style=for-the-badge&logo=readthedocs&logoColor=fff)](./Utility-Billing-Settings)

#### 👥 1.2 Customer Grouping

- Segment customers (e.g., Residential, Commercial) for tailored billing
  🔗 [Customer Groups](https://docs.erpnext.com/docs/user/manual/en/customer-group)

#### 💲 1.3 Price Lists & Tariffs

- Define prices based on customer type, block rates, or service tiers
  🔗 [Price Lists](https://docs.erpnext.com/docs/user/manual/en/price-lists)

### 📊 **2. Billing Management**

#### ⛽ 2.1 Meter Reading

**Steps:**

1. Select Customer
2. Add Utility Item & Enter Current Reading
3. System fetches previous reading & calculates usage
4. Auto creates Sales Order on Submit

#### 📝 2.2 Service Requests

**Flow:**

1. Add Request → Survey → BOM → Sales Order
2. New Meter Numbers may be assigned during request
3. Auto-create Customer profile & meter linkage

#### 🧮 2.3 Mass Billing

**Steps:**

1. Select Sales Orders
2. Menu → Create Sales Invoice
3. Background job auto-generates invoices

### 📌 **3. Important Notes**

#### 🔧 3.1 Item Configuration

- ✅ Tick "Is Utility Item" to mark billable services

#### 📟 3.2 Meter Numbers

- Managed as **Serial Numbers**, assigned via **Warranty Claim**

## 📊 **Visual Process Flows**

### 🔌 **Utility Service Request Process**

```mermaid
graph TD
    A["Customer / Lead / Prospect (CRM)"] --> B["Create Service Request"]
    B --> C["Create Customer"]
    C --> D["Create Site Survey"]
    D --> H["Create BOM"]
    H --> G
    H --> F
    C --> F["Create Sales Order"]
    C --> G["Create Sales Invoice"]
```

💡 Customer can be automatically created on submit, depending on configuration in settings (**Utility Billing Settings**).

### 🔌 **Utility Billing Workflow**

```mermaid
graph TD
    A[Service Request] --> B{Meter Reading}
    B --> C[Sales Order]
    C --> D[Sales Invoice]
    D --> E[Payment]
```

## 🚀 Quick Navigation

[![Home](https://img.shields.io/badge/Home-DEF4FF?style=for-the-badge&logo=github&logoColor=000)](https://github.com/navariltd/utility-billing)
[![Full Documentation](https://img.shields.io/badge/Full_Documentation-6366F1?style=for-the-badge&logo=readthedocs&logoColor=fff)](https://github.com/navariltd/utility-billing/wiki)
[![ERPNext Docs](https://img.shields.io/badge/ERPNext_Docs-FF6B6B?style=for-the-badge&logo=erpnext&logoColor=fff)](https://docs.erpnext.com)
[![Frappe Framework](https://img.shields.io/badge/Frappe_Framework-00C49A?style=for-the-badge&logo=frappe&logoColor=fff)](https://frappeframework.com/docs)
[![Community Forum](https://img.shields.io/badge/Community_Forum-F59E0B?style=for-the-badge&logo=discourse&logoColor=fff)](https://discuss.frappe.io)
[![Report Issue](https://img.shields.io/badge/Report_Issue-E63946?style=for-the-badge&logo=githubissues&logoColor=fff)](https://github.com/navariltd/utility-billing/issues)
[![Website](https://img.shields.io/badge/Website-1E293B?style=for-the-badge&logo=googlechrome&logoColor=fff)](https://navari.co.ke)
