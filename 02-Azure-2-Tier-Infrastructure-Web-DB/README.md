# ☁️ Azure 2-Tier Infrastructure Lab

## 📌 Project Overview
This lab demonstrates configuring a secure 2-tier infrastructure on Microsoft Azure containing a Web Server (WEBSRV) and a Database Server (DBSRV).

## 📐 Infrastructure Details
- **Virtual Network (VNet):** `Srv-VNet` (192.168.0.0/16)
- **Subnet:** `Srv-Subnet` (192.168.10.0/24)
- **Network Security Group (NSG):** `Srv-NSG` with restricted access to specific public IP (RDP, HTTP, HTTPS)
- **VM Configurations:**
  - `WEBSRV`: Windows Server 2022, 127 GiB SSD OS Disk, 256 GiB HDD Data Disk, Public IP attached.
  - `DBSRV`: Windows Server 2022, 127 GiB SSD OS Disk, 256 GiB HDD Data Disk, Private IP only.
- **Storage:** Azure File Share mounted as a Map Drive (Z:) on both VMs.

## 🚀 Key Implementations
1. Configured VNet and custom Subnet.
2. Restricted NSG Inbound rules for administrative and web access.
3. Created and attached Standard HDD Data Disks (256 GiB) to both VMs.
4. Deployed IIS Web Server on `WEBSRV` and published default site.
5. Mounted Azure File Share via PowerShell SMB on both nodes.
6. Disassociated Public IP from `DBSRV` for security and accessed it internally via `WEBSRV` using Private IP.
## ⚙️ Automated PowerShell Scripts Used

### 1. Installing IIS Web Server & Management Tools (on WEBSRV)
```powershell
# Install Web Server (IIS)
Install-WindowsFeature -Name Web-Server -IncludeManagementTools

# Verify IIS installation
Get-Service W3SVC
```

### 2. Configuring Local Windows Firewall for HTTP Traffic
```powershell
# Create Inbound Rule for Port 80
New-NetFirewallRule -DisplayName "Allow HTTP Traffic" -Direction Inbound -Protocol TCP -LocalPort 80 -Action Allow
```

### 3. Mounting Azure File Share via SMB (Drive Z:)
```powershell
# Test SMB Port 445 connectivity
$connectTestResult = Test-NetConnection -ComputerName <StorageAccountName>.file.core.windows.net -Port 445

# Map Azure File Share to Z: Drive
if ($connectTestResult.TcpTestSucceeded) {
    cmd.exe /C "cmdkey /add:`"<StorageAccountName>.file.core.windows.net`" /user:`"localhost\<StorageAccountName>`" /pass:`"<StorageAccountKey>`""
    New-PSDrive -Name Z -PSProvider FileSystem -Root "\\<StorageAccountName>.file.core.windows.net\<FileShareName>" -Persist
} else {
    Write-Error -Message "Unable to reach the storage account via port 445."
}
```
## 📸 Screenshots & Proof of Work

<img width="1536" height="1024" alt="WhatsApp Image 2026-04-23 at 8 33 05 PM" src="https://github.com/user-attachments/assets/ef9f302e-c1dd-4a10-9c77-0d2682e5312b" />
<img width="1918" height="1035" alt="Screenshot 2026-08-04 123136" src="https://github.com/user-attachments/assets/e8101e65-f19a-4c81-9f7a-164d115f7a7f" />
<img width="1918" height="1035" alt="Screenshot 2026-08-04 124909" src="https://github.com/user-attachments/assets/af7b7756-db4b-4af1-acbf-d298f99792c8" />
<img width="1918" height="1032" alt="Screenshot 2026-08-04 131453" src="https://github.com/user-attachments/assets/e94d754d-6224-4953-bfc1-dda182b69098" />
<img width="1918" height="1032" alt="Screenshot 2026-08-04 125858" src="https://github.com/user-attachments/assets/f217e9c6-7ed0-4ad3-ab23-6c128577d17a" />
<img width="1918" height="1078" alt="Screenshot 2026-08-07 093330" src="https://github.com/user-attachments/assets/fc19e802-f34d-4c19-93cc-45fcb042916b" />
<img width="1918" height="1078" alt="Screenshot 2026-08-04 134603" src="https://github.com/user-attachments/assets/efb5f499-cf21-43b8-a939-20b376483fa2" />
<img width="1918" height="1077" alt="Screenshot 2026-08-07 090449" src="https://github.com/user-attachments/assets/cc4b8954-3557-45fe-a1f9-741951e0e999" />
<img width="1918" height="1078" alt="Screenshot 2026-08-04 135210" src="https://github.com/user-attachments/assets/50f73913-c1f2-4961-9d0c-eedeefa85944" />








