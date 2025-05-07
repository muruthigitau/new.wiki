# I. 🔌 **Utility Billing**

---

### 🧩 **Main Functionalities**

### 🔌 **Utility Billing**

- 💬 Service Request Management
- 📏 Meter Reading
- 💰 Tariff Management
- 🧾 Bulk Billing (Mass Billing)

---

## 🔍 **Key Features**

---

### 🧾 **1. Utility Billing**

<h4 style="display:flex; justify-content:space-between; align-items:center;">
  <span>🛠️ 1.1  <a href="./Utility-Billing-Settings.md">Utility Billing Settings</a></span>
  <a href="./Utility-Billing-Settings.md">
    <button style="background:#6f42c1; color:white; padding:6px 14px; border:none; border-radius:6px; font-size:14px; cursor:pointer;">
      👉 Explore More
    </button>
  </a>
</h4>

####

Configure utility preferences in the **Utility Settings** doctype.

<p>
  <img src="./images/utility-settings.png" alt="Utility Settings Screenshot" width="100%" style="border-radius: 10px; margin-top: 10px;">
</p>

Key Fields:

- 🔄 **Sales Order / Invoice / Stock Entry Creation State** — Choose "Draft" or "Submitted"
- 📦 **Merge Sales Orders** — One invoice per customer across multiple orders

#### 👥 1.2 Customer Grouping

- Segment customers (e.g., Residential, Commercial) for tailored billing  
  🔗 [Customer Groups](https://docs.erpnext.com/docs/user/manual/en/customer-group)

#### 💲 1.3 Price Lists & Tariffs

- Define prices based on customer type, block rates, or service tiers  
  🔗 [Price Lists](https://docs.erpnext.com/docs/user/manual/en/price-lists)

---

### 📊 **2. Billing Management**

#### ⛽ 2.1 Meter Reading

<p>
  <img src="./images/meter-reading.png" alt="Meter Reading Screenshot" width="100%" style="border-radius: 10px; margin-top: 10px;">
</p>

Steps:

1. Select Customer
2. Add Utility Item & Enter Current Reading
3. System fetches previous reading & calculates usage
4. Auto creates Sales Order on Submit

#### 📝 2.2 Service Requests

<p>
  <img src="./images/utility-service-request.png" alt="Service Request Screenshot" width="100%" style="border-radius: 10px; margin-top: 10px;">
</p>

Flow:

1. Add Request → Survey → BOM → Sales Order
2. New Meter Numbers may be assigned during request
3. Auto-create Customer profile & meter linkage

<p>
  <img src="./images/service_request_details_tab.png" alt="Service Request - Details Tab" width="100%" style="border-radius: 10px; margin-top: 10px;">
</p>

<p>
  <img src="./images/service_request_salesorder_modal.png" alt="Service Request - Sales Order Modal" width="100%" style="border-radius: 10px; margin-top: 10px;">
</p>

<p>
  <img src="./images/service_request_salesinvoice_modal.png" alt="Service Request - Sales Invoice Modal" width="100%" style="border-radius: 10px; margin-top: 10px;">
</p>

#### 🧮 2.3 Mass Billing

<p>
  <img src="./images/mass-billing.png" alt="Mass Billing Screenshot" width="100%" style="border-radius: 10px; margin-top: 10px;">
</p>

Steps:

1. Select Sales Orders
2. Menu → Create Sales Invoice
3. Background job auto-generates invoices

---

### 📌 **3. Important Notes**

#### 🔧 3.1 Item Configuration

- ✅ Tick "Is Utility Item" to mark billable services
<p>
  <img src="./images/is_utility_item.png" alt="Is Utility Screenshot" width="100%" style="border-radius: 10px; margin-top: 10px;">
</p>

#### 📟 3.2 Meter Numbers

- Managed as **Serial Numbers**, assigned via **Warranty Claim**
<p>
  <img src="./images/meter-number.png" alt="Warranty Claim Screenshot" width="100%" style="border-radius: 10px; margin-top: 10px;">
</p>

---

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

> 💡 Customer can be automatically created on submit, depending on configuration in settings. **Utility Billing Settings**.

---

### 🔌 **Utility Billing Workflow**

```mermaid
graph TD
    A[Service Request] --> B{Meter Reading}
    B --> C[Sales Order]
    C --> D[Sales Invoice]
    D --> E[Payment]
```

---

## Quick Navigation

  <a href="https://github.com/navariltd/utility-billing">
    <img src="https://img.shields.io/badge/Home-DEF4FF?style=for-the-badge&logo=github&logoColor=000" alt="Home">
  </a>
  
  <a href="https://github.com/navariltd/utility-billing/wiki">
    <img src="https://img.shields.io/badge/Full_Documentation-6366F1?style=for-the-badge&logo=readthedocs&logoColor=fff" alt="Docs">
  </a>
  
  <a href="https://docs.erpnext.com">
    <img src="https://img.shields.io/badge/ERPNext_Docs-FF6B6B?style=for-the-badge&logo=erpnext&logoColor=fff" alt="ERPNext Docs">
  </a>
  
  <a href="https://frappeframework.com/docs">
    <img src="https://img.shields.io/badge/Frappe_Framework-00C49A?style=for-the-badge&logo=frappe&logoColor=fff" alt="Frappe">
  </a>
  
  <a href="https://discuss.frappe.io">
    <img src="https://img.shields.io/badge/Community_Forum-F59E0B?style=for-the-badge&logo=discourse&logoColor=fff" alt="Forum">
  </a>
  
  <a href="https://github.com/navariltd/utility-billing/issues">
    <img src="https://img.shields.io/badge/Report_Issue-E63946?style=for-the-badge&logo=githubissues&logoColor=fff" alt="Issues">
  </a>
  
  <a href="https://navari.co.ke">
    <img src="https://img.shields.io/badge/Website-1E293B?style=for-the-badge&logo=googlechrome&logoColor=fff" alt="Website">
  </a>
