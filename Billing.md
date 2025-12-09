# Skylus Cloud – Billing Feature Documentation

## 1. Overview

Skylus Cloud provides automated billing for virtual infrastructure resources:

- Virtual Machines (VMs)
- Volumes
- vCPUs

Billing is calculated **on an hourly basis** according to the resources consumed.  
The billing engine is directly linked to **Machine Types** configured by the SuperAdmin and is visible to Tenant users in their portal.

---

## 2. Roles

### 2.1 SuperAdmin

- Creates and manages **Machine Types**.
- Defines pricing based on resource configuration (RAM, vCPU, Disk, etc.).
- Controls which Machine Types are available to tenants.

### 2.2 Tenant User

- Launches VMs/resources using predefined Machine Types.
- Views usage and cost in the **Billing** section of the portal.
- Gets transparency about hourly charges.

---

## 3. SuperAdmin Configuration Flow

### 3.1 Navigation

1. Log in as **SuperAdmin**.
2. Go to:  
   **Administration → Machine Type → Create New Machine Type**

_Optional screenshot placeholder:_  
`![Create Machine Type Screen](create-machine-type.png)`

---

### 3.2 Create Machine Type – Form Fields

| Field Name              | Description                                             | Required |
|-------------------------|---------------------------------------------------------|----------|
| **Name**                | Human-readable name of the Machine Type                | Yes      |
| **Disk Size (in GB)**   | Default disk size allocated to instances               | Yes      |
| **RAM (in MB)**         | Amount of RAM allocated to instances                   | Yes      |
| **vCPUs**               | Number of virtual CPUs                                 | Yes      |
| **RXTX Factor**         | Network throughput / bandwidth factor                  | Yes      |
| **Pricing (Optional)**  | Hourly cost for this Machine Type                      | No       |
| **SWAP (in MB)**        | Optional swap memory                                   | No       |
| **Tags**                | Optional tags, comma (`','`) separated                 | No       |

> While `Pricing` is marked as optional in the UI, in billing use-cases it is recommended to configure it so that proper hourly cost is generated.

**Example**

![alt text](image-1.png)
---

### 3.3 Pricing Behaviour

When the SuperAdmin sets **Pricing** for a Machine Type:

- This value becomes the **base hourly rate** for any VM launched with that Machine Type.
- Billing service uses this value to calculate the total cost while the instance is running.
- Different Machine Types can have different prices based on resource configuration (e.g., higher vCPUs and RAM → higher price).

---

## 4. Tenant Flow & Automatic Billing

### 4.1 Tenant Login & Resource Creation

1. Tenant logs in using **Tenant credentials**.
2. Navigates to **Compute** (or relevant section) to create a VM.
3. Chooses a **Machine Type** (created by SuperAdmin).
4. Launches the VM / resource.

Once the resource is launched:

- Skylus starts tracking the runtime of the instance.
- Billing is accumulated automatically on an **hourly** basis.

---

### 4.2 Conceptual Billing Logic

For each running instance:

```text
Hourly Cost = MachineType_Pricing × Hours_of_Runtime
