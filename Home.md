<!-- Utility Billing & Property Management -->

# 💡 Utility Billing & Property Management

The **Utility Billing & Property Management App** is a powerful addition to [ERPNext](https://erpnext.com), designed to streamline **utility billing**, **property leasing**, and **tenant management**. Ideal for municipal utilities, real estate managers, and property developers.

![Overview](./images/workspace.png)

---

## 🔌 [Utility Billing](./Utility-Billing.md)

A comprehensive module for managing utility services (water, electricity, gas, etc.) with end-to-end billing automation.

#### **Core Features**

1. **🔧 Configurable Billing**

   - Customizable tariffs, price lists, and customer grouping (residential/commercial)
   - Auto-generated sales orders/invoices (draft or submitted)

2. **📟 Meter & Service Management**

   - Track consumption via **meter readings**
   - **Service requests** workflow: Survey → BOM → Billing
   - Meter numbers as serial numbers

3. **⚡ Bulk Operations**

   - **Mass billing** for multiple customers
   - Merge sales orders per customer

4. **🔄 Automated Workflows**
   - Customer creation from service requests
   - Flow: Meter Reading → Sales Order → Invoice → Payment

#### **Key Integrations**

- **CRM**: Leads → Customers
- **Inventory**: Meters as serials
- **Accounting**: Auto-invoicing

[![Explore More](https://img.shields.io/badge/%F0%9F%91%89%20Explore%20More-6f42c1?style=for-the-badge&logo=github)](./Utility-Billing.md)

---

## 🏢 [Property Management](./Property-Management.md)

The Property Management module provides an end-to-end solution for rental operations — from onboarding tenants to recurring rent invoicing and utility billing.

- 🏠 Property structuring (Project → Building → Unit)
- 📝 Service Requests from tenants
- 📄 Contract generation
- 💰 Deposit collection
- 🔁 Rent invoicing via Auto Repeat
- ⚡ Utility billing integration

## [![Explore More](https://img.shields.io/badge/%F0%9F%91%89%20Explore%20More-6f42c1?style=for-the-badge&logo=github)](./Property-Management.md)

## 🧾 Key Doctypes & Customizations

Explore the doctypes that power the system. Below are categorized lists of **new doctypes** and **customizations**.

### ✨ Customized Doctypes

- 📑 [Contract](./doctypes/Contract.md)
- 🧾 [Sales Invoice](./doctypes/Sales%20Invoice.md)
- 📦 [Item](./doctypes/Item.md)
- 💲 [Item Price](./doctypes/Item%20Price.md)

### 🆕 New Doctypes

- 🏠 [Utility Property](./doctypes/Utility%20Property.md)
- 📨 [Utility Service Request](./doctypes/Utility%20Service%20Request.md)
- 📊 [Utility Bill Structure](./doctypes/Utility%20Bill%20Structure.md)
- 📈 [Utility Tariff Block](./doctypes/Utility%20Tariff%20Block.md)
- 🔢 [Meter Reading](./doctypes/Meter%20Reading.md)

---

## 🛠️ Installation (Self-Hosted)

```bash
# Install Frappe Bench
https://github.com/frappe/bench

# Install ERPNext
https://github.com/frappe/erpnext

```

Clone this app into your apps folder and run:

```bash
bench get-app utility_billing https://github.com/navariltd/utility-billing.git
bench --site [site_name] install-app utility_billing
```

---

## 📚 Documentation & Support

Need help? Browse detailed guides, FAQs, or open an issue in our GitHub repo.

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
