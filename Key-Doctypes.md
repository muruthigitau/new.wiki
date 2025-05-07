# 🧾 **Doctypes Summary**

## 📋 A. Utility Service Request

- Captures customer service needs, request type, and associated meters
- Includes survey, material BOM, and workflow logic

## 📏 B. Meter Reading

- Captures periodic consumption data for customers
- Auto-calculates bills from usage and tariffs

## ⚙️ C. Utility Billing Settings

> Define how utility billing processes are managed across the system—including the creation of sales orders, invoices, stock entries, customer records, and the application of penalties. These preferences are configurable in the **Utility Settings** doctype to ensure automated, accurate, and consistent billing operations tailored to your workflow.

![Utility Settings Screenshot](./utility_billing/docs/images/utility-settings.png)

#### 📋 Key Fields and Descriptions

##### 🔄 **Sales Order / Invoice / Stock Entry States**

- **Sales Order Creation State**
  Choose the default status for new Sales Orders:

  - `Draft`: Can be edited before submission
  - `Submitted`: Locked from edits, affects downstream documents

- **Sales Invoice Creation State**
  Same as above, but applies to Sales Invoices.

- **Stock Entry Creation State**
  Determines the default status for stock movements related to utility billing.

##### 🧾 **Invoicing Options**

- **Create Single Invoice for Multiple Sales Orders per Customer**
  If enabled, merges multiple sales orders from the same customer into one invoice, simplifying billing.

- **Sales Invoice Auto Repeat Frequency**
  Sets how often invoices should auto-generate for recurring utility services:
  Options: Daily, Weekly, Monthly, Quarterly, Half-yearly, Yearly.

- **Sales Invoice Grace Period (in days)**
  Number of days after invoice posting before it is considered overdue.

##### 🧑‍🔧 **Service Request Settings**

- **Create Customer from Utility Service Request on Submit**
  Automatically creates a Customer record when a Utility Service Request is submitted.

- **Enable Extra Rows for SO/SI Creation**
  Adds additional rows in Sales Orders and Sales Invoices for advanced configurations.

- **Require Contract Before SO/SI/Customer Creation**
  Prevents generating Sales Orders, Invoices, or Customer records unless a contract is linked first.

##### ⚖️ **Penalty Settings**

- **Apply Penalty**
  Enables late payment penalties.

- **Penalty Type**
  Type of penalty to apply:

  - `Percentage`: A percentage of the invoice amount
  - `Fixed Amount`: A flat amount penalty

- **Penalty Value**
  The actual value of the penalty:

  - If type is `Percentage`, input as a percentage (e.g. 2)
  - If type is `Fixed Amount`, input a currency value (e.g. 500)

- **Penalty Grace Period (days)**
  Days after the due date before penalties start applying.

- **Recurring Penalty**
  If enabled, penalties will continue to apply periodically after the grace period.

- **Recurrence Interval (in days)**
  How often to apply recurring penalties (e.g., every 7 days).

- **Max Penalty Cap**
  Maximum penalty amount that can accumulate to avoid overcharging.

---

### 🧾 Sales Order & Invoice Customization

- Tracks readings & rates via **custom child tables**
- Links tariff blocks per item for billing precision

---

## 📋 D. **Utility Service Request**

**Core Purpose**: Handle **utility service requests** _and_ **property leasing workflows** — from tenant onboarding to recurring rent billing — within a single document.

---

### 🏗 **Key Features**

### **1. Property & Lease Management**

| **Function**            | **How It Works**                                                              |
| ----------------------- | ----------------------------------------------------------------------------- |
| **Tenant Onboarding**   | Create from Lead/Customer → Auto-generate Customer profile & Contract         |
| **Property Assignment** | Link units via `requested_properties` (child table)                           |
| **Deposit Handling**    | Generate **Sales Order** for security deposits directly from the request      |
| **Recurring Rent**      | Auto-create **Sales Invoices** using `auto_repeat` (monthly/quarterly/yearly) |

---

### **2. Key Fields for Property Workflows**

| **Field**                | **Purpose**                                                            |
| ------------------------ | ---------------------------------------------------------------------- |
| `requested_properties`   | Select property units (e.g., Building A-101) and their associated info |
| `frequency`              | Set rent billing cycle (Monthly/Quarterly etc)                         |
| `start_date`/`end_date`  | Define lease period                                                    |
| `payment_terms_template` | Configure payment terms for invoices                                   |

---
