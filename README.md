# Active-Directory-Federation-Services

# AD FS Relying Party Trust Certificate Expiry Report  
PowerShell Automation for Identity Governance & Certificate Lifecycle Management

---

## 📌 Overview

This PowerShell script automatically gathers and analyzes **AD FS Relying Party Trust (RPT)** certificate information, identifies expired and soon-to-expire certificates, generates a professional HTML dashboard, exports raw data to CSV, and sends an email notification.

It is designed to prevent SSO outages caused by certificate expiration and to provide identity/security teams with clear visibility of AD FS certificate posture.

---

## 🚀 Features

### ✔ Certificate Discovery
- Retrieves all **Encryption** and **Signature Verification** certificates from each AD FS Relying Party.
- Detects RPTs missing certificates.

### ✔ Certificate Health Analysis
- Calculates **days until expiry**
- Flags **expired** certificates
- Flags certificates **expiring within X days** (customizable)

### ✔ Automated Reporting
- Generates a clean HTML dashboard using PSWriteHTML
- Produces a CSV report for audit and long-term tracking
- Sends the HTML report via email with the CSV attached

### ✔ Operational Insights
- Helps prevent unexpected authentication failures
- Provides early warning for certificate lifecycle management
- Useful for audit, compliance, and governance tasks

---

## 📁 Output Files

| File | Description |
|------|-------------|
| `ADFS_RP_Certificate_Report_yyyyMMdd_HHmmss.html` | Full visual HTML report |
| `ADFS_RP_Certificate_Report_yyyyMMdd_HHmmss.csv`  | Raw data export for analysis or audit |

Both files are saved in the configured **OutputFolder**.

---

## 📦 Requirements

### Modules
- **ADFS**  
- **PSWriteHTML**

You can install PSWriteHTML with:

```powershell
Install-Module PSWriteHTML -Scope AllUsers

### PowerShell Script Flow

                      +-----------------------------+
                      |  Scheduled PowerShell Task  |
                      |  Send-AdfsRpCertificate...  |
                      +-------------+---------------+
                                    |
                                    v
                        +---------------------+
                        | Load AD FS Module   |
                        +---------+-----------+
                                  |
                                  v
                +---------------------------------------+
                | Query AD FS for Relying Party Trusts  |
                | Get-AdfsRelyingPartyTrust             |
                +-----------------+---------------------+
                                  |
                                  v
                    +-------------------------------+
                    | Extract Certificates           |
                    | Encryption / Signature         |
                    +--------------+----------------+
                                   |
                                   v
                       +-----------------------------+
                       | Calculate Expiry Details    |
                       | DaysToExpiry, Status        |
                       +---------------+-------------+
                                       |
                                       v
                   +---------------------------------------+
                   | Classify Certificates                  |
                   |  - Expired                             |
                   |  - Expiring Soon                       |
                   |  - Healthy                             |
                   +---------+-----------+-----------------+
                             |           |
                             v           v
                +----------------+   +----------------+
                | Generate HTML  |   | Export CSV     |
                | Dashboard      |   | Raw Data       |
                +--------+-------+   +--------+-------+
                         |                    |
                         +---------+----------+
                                   |
                                   v
                   +----------------------------------------+
                   | Send Email Notification                 |
                   | - HTML embedded report                  |
                   | - CSV attached                          |
                   +-----------------+------------------------+
                                     |
                                     v
                       +-----------------------------+
                       | IAM / AD / Security Team    |
                       | Reviews certificate status   |
                       | Plans rotation as needed     |
                       +-----------------------------+
