# Windows Hyper\-V Containerization \(Needs Docker Desktop\)

> How do I enable containerization through Hyper-V?

To enable containerization through Hyper-V on Windows, you must activate two specific Windows features: **Hyper-V** and **Containers**. This setup allows you to run **Windows containers** with Hyper-V isolation or use the Hyper-V backend for Docker without WSL2.


---


## Prerequisites

- **Windows Edition**: **Pro**, **Enterprise**, or **Education** (Hyper-V is not natively available on Home editions).
- **BIOS/UEFI**: Hardware virtualization (**Intel VT-x** or **AMD-V**) must be enabled.
- **Permissions**: You must run commands as **Administrator**.

---

##  Step 1: Enable Features via PowerShell

Open **PowerShell** as Administrator and run the following command to enable both the Hyper-V hypervisor and the Containers feature simultaneously:

```
Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Hyper-V -All
Enable-WindowsOptionalFeature -Online -FeatureName Containers -All
```

- The `-All` flag ensures all sub-components and management tools are installed.
- You will be prompted to restart the computer. Type **Y** and press **Enter** to reboot immediately, or restart manually later. 


---

## Step 2: Verify Installation

After rebooting, confirm the features are active by running:

```
Get-WindowsOptionalFeature -Online -FeatureName Microsoft-Hyper-V-All
Get-WindowsOptionalFeature -Online -FeatureName Containers
```

Both commands should return a `State` of **Enabled**.  You can also open **Hyper-V Manager** from the Start menu to verify the hypervisor is operational. 



---

 Step 3: Configure Docker (Optional)

If your goal is to run Docker containers:

1. Install **Docker Desktop** in **All Users** mode (required for Hyper-V backend).
2. Right-click the Docker tray icon and select **Switch to Windows containers**.
3. Docker will now use the Hyper-V backend instead of WSL2.

To run a container with explicit Hyper-V isolation (useful for kernel version mismatches), use:



---

>  The request is to run containerization on Windows without Docker Desktop.  This says I MUST have Docker desktop.  Is there another way?
