# ✅ **CORE HR MODULE** 

Core HR (also called **Workforce Administration**) is the **foundation module** in Oracle HCM Fusion. Everything else in HCM depends on Core HR because it contains the main employee data.
Think of Core HR as the **central brain of the system**.

---

# ✅ 1️⃣ **Purpose of Core HR** 

Core HR manages the full employment lifecycle:

- Add new hires
    
- Manage personal and job-related information
    
- Organizational structures
    
- Positions and jobs
    
- Employee assignments
    
- Work schedules and locations
    
- Promotions and transfers
    
- Terminations
    

All employee-related actions and history start in Core HR.

---

# ✅ 2️⃣ **Key Data Stored in Core HR** 
Core HR stores:

✅ Personal info  
✅ National IDs and passports  
✅ Contact details  
✅ Employment data  
✅ Job and position information  
✅ Grade and step  
✅ Department, organization, business unit  
✅ Salary basis and current salary  

## 🧍‍♂️ **1. Personal Information** 

- Full name (First, Middle, Last)
    
- Name in multiple languages (Arabic/English)
    
- Date of birth
    
- Gender
    
- Marital status
    
- Nationality
    
- Religion (depending on legislation)
    
- Blood type
    
- Country of birth
    
- Disability information (if enabled)
    
- Ethnicity (in some countries)
    

---

## 🪪 **2. Personal Identification Data** 

- National ID (Iqaama / Civil ID)
    
- Passport number
    
- Driving license number
    
- Visa information
    
- Work permit information
    
- Identification type / expiration date
    

---

## 📞 **3. Contact Information** 

- Home address
    
- Work address
    
- Email address (personal and work)
    
- Phone numbers (mobile, home, work)
    
- Emergency contacts
    

---

## 👨‍💼 **4. Employment Information** 

This is the core of Core HR.

- Person number (Employee ID)
    
- Assignment number
    
- Assignment status (Active / Inactive)
    
- Worker type (Employee / Contingent / Pending)
    
- Employment category (full time / part time / contractor)
    
- Probation period
    
- Effective dates of employment
    

---

## 🏢 **5. Job & Position Information** 

- Job code and job name
    
- Job family
    
- Position name
    
- Position code
    
- Position status (Active / Inactive)
    
- Location of the position
    
- Reporting manager
    
- Department/organization attached to job/position
    

---

## 🧱 **6. Grade & Step Information** 

- Grade ID
    
- Grade name
    
- Grade step
    
- Grade hierarchy
    
- Grade start date
    
- Grade end date
    

---

## 🗂️ **7. Organizational Structure Information** 

- Business unit
    
- Legal employer
    
- Department
    
- Location
    
- Division
    
- Cost center
    

These define where the employee "belongs" in the hierarchy.

---

## 💵 **8. Salary and Compensation Basics** 

Note: Core HR stores basic compensation setup, while Payroll does the calculations.

Stored in Core HR:

- Salary basis
    
- Salary currency
    
- Salary amount (only latest record)
    
- Payroll assignment linkage
    
- Compensation eligibility data

---

# ✅ 3️⃣ **[[Core HR Terminologies]]** 

### 🔹 **Job** 

Represents role or function (e.g., Accountant, HR Specialist)

### 🔹 **Position** 

Represents a specific place inside org  
Example: _Accountant in Finance Department_

### 🔹 **Grade** 

Represents salary level  
Example: _Grade 8, Step 1_

### 🔹 **Assignment** 

The connection between an employee and:

- job
    
- position
    
- department
    
- manager
    
- grade
    
- payroll
    
- salary
    

Assignment is the **heart** of Core HR.

---

# ✅ 4️⃣ **Core HR Features** 

### ✅ **Employment Models** 

Fusion supports multiple models:

- Single Assignment
    
- Multiple Assignment
    
- Contingent Worker
    
- Pending Worker
    

---

### ✅ **Effective Dates** 

Oracle Fusion does not delete old information.  
Everything is saved with start and end date.

This is called **effective dating**.

---

### ✅ **Approval Workflows** 

Core HR uses BPM to manage approvals such as:

- Change salary → Manager approves
    
- Promotion → HR approves
    
- Transfer → Department head approves

---

# ✅ 5️⃣ **Integrations from Core HR** 

Core HR integrates with many modules:

### 💼 Payroll

Uses:

- assignment
    
- grade
    
- salary
    
- payment method
    

### 🏖️ Absences

Uses:

- personal information
    
- work schedule
    
- employment status
    

### 🎯 Talent Management

Uses:

- performance evaluations
    
- goals
    

### 🧮 Compensation

Uses:

- salary basis
    
- job
    
- grade
    
- organization
    

---

# ✅ 6️⃣ **Reporting Tools Used in Core HR** 

- OTBI
    
- BI Publisher
    
- HCM Extract
    
- HDL files
    

These tools retrieve employee data from Core HR.

---

# ✅ 7️⃣ **Common Tables in Core HR** 

| Purpose              | Table                    |
| -------------------- | ------------------------ |
| People               | PER_ALL_PEOPLE_F         |
| Assignments          | PER_ALL_ASSIGNMENTS_F    |
| Jobs                 | PER_JOBS_F               |
| Positions            | HR_ALL_POSITIONS_F       |
| Grades               | PER_GRADES               |
| Organizations        | HR_ORGANIZATION_UNITS_F  |
| Locations            | HR_LOCATIONS_ALL         |
| Person legislation   | PER_PEOPLE_LEGISLATIVE_F |
| National identifiers | PER_NATIONAL_IDENTIFIERS |
