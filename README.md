# Microsoft 365 & Azure Administration Lab

## Overview
This repository documents my hands-on experience with Microsoft 365 and Azure administration tasks. The lab environment was designed to simulate real-world enterprise scenarios and practice essential IT support and cloud administration skills.

## Lab Environment Setup

### Prerequisites
- Microsoft 365 Developer Tenant
- Azure Subscription
- Test devices (iOS, Windows, Android)
- Administrative access to M365 and Azure portals

## Lab Exercises Completed

### 1. Microsoft 365 Developer Tenant Setup
**Objective**: Establish a development environment for testing M365 services

**Steps Performed**:
- Registered for Microsoft 365 Developer Program
- Created developer tenant with sample data
- Configured administrative accounts
- Verified tenant functionality and access

**Skills Demonstrated**:
- Tenant provisioning and configuration
- Administrative account management
- Developer environment setup

### 2. Help Desk Operations - User Management
**Objective**: Practice common daily help desk tasks in M365 environment

**Activities Completed**:
- **User Provisioning**: Created multiple test user accounts with different roles
- **License Assignment**: Allocated various M365 licenses (E3, E5, Business Premium)
- **Password Resets**: Performed bulk and individual password reset operations
- **Group Management**: Created security and distribution groups

**Tools Used**:
- Microsoft 365 Admin Center
- Azure Active Directory
- PowerShell (MSOnline/Graph modules)

**Skills Demonstrated**:
- User lifecycle management
- License optimization
- Security best practices
- Bulk operations

### 3. Exchange Online & Outlook Troubleshooting
**Objective**: Resolve common email-related issues in enterprise environments

**Issues Resolved**:
- **Mail Flow Problems**: 
  - Diagnosed and fixed transport rule conflicts
  - Resolved connector configuration issues
  - Troubleshot message trace analysis
- **Profile Configuration**:
  - Created and repaired Outlook profiles
  - Configured manual account setup
  - Resolved authentication issues
- **Send/Receive Errors**:
  - Fixed SMTP/IMAP connectivity issues
  - Resolved calendar synchronization problems
  - Debugged mobile device email setup
- **OST/PST Management**:
  - Performed OST file repairs using ScanPST
  - Migrated PST data to Exchange Online
  - Configured auto-archive policies

**Tools Used**:
- Exchange Online Admin Center
- Outlook client diagnostics
- Microsoft Remote Connectivity Analyzer
- ScanPST.exe utility
- Message Trace tools

### 4. Microsoft Intune Mobile Device Management (MDM)
**Objective**: Implement comprehensive device management across multiple platforms

**Implementation Details**:
- **Device Enrollment**: Successfully enrolled 5+ test devices
  - 2x Windows 10/11 devices
  - 2x iOS devices (iPhone/iPad)
  - 1x Android device
- **Compliance Policies**: 
  - Created device compliance rules
  - Implemented conditional access policies
  - Set up device encryption requirements
- **Application Management**:
  - Deployed company apps remotely
  - Configured app protection policies
  - Managed app updates and removals
- **Security Configuration**:
  - Implemented PIN/password policies
  - Configured device wipe capabilities
  - Set up location-based restrictions

**Technologies Used**:
- Microsoft Endpoint Manager (Intune)
- Azure Active Directory
- Company Portal app
- Configuration profiles

### 5. Azure Infrastructure & Integration
**Objective**: Deploy and manage Azure resources integrated with M365 services

**Azure Components Deployed**:
- **Virtual Machines**: 
  - Created Windows Server 2019/2022 VMs
  - Configured domain controllers
  - Set up hybrid connectivity
- **Azure AD Connect**: 
  - Implemented directory synchronization
  - Configured password hash synchronization
  - Set up seamless SSO
- **Microsoft Teams Integration**:
  - Deployed Teams for enterprise
  - Configured calling policies
  - Set up meeting room resources
- **Multi-Factor Authentication (MFA)**:
  - Enabled conditional access policies
  - Configured authentication methods
  - Implemented risk-based policies

**Skills Acquired**:
- Hybrid identity management
- Virtual machine administration
- Network security configuration
- Identity protection strategies

## Key Learning Outcomes

### Technical Skills Developed
- ✅ Microsoft 365 tenant administration
- ✅ Exchange Online management and troubleshooting
- ✅ Intune device management across platforms
- ✅ Azure virtual machine deployment and management
- ✅ Hybrid identity configuration with Azure AD Connect
- ✅ Multi-factor authentication implementation
- ✅ PowerShell automation for administrative tasks

### Practical Experience Gained
- Help desk ticket resolution workflows
- Enterprise mobility management strategies
- Cloud-to-on-premises integration patterns
- Security compliance and policy enforcement
- Troubleshooting methodologies for cloud services

## Lab Architecture

```
┌─────────────────────────────────────────────────────────┐
│                 Microsoft 365 Tenant                    │
│  ┌─────────────────┐  ┌─────────────────┐              │
│  │  Exchange       │  │    SharePoint   │              │
│  │  Online         │  │    Online       │              │
│  └─────────────────┘  └─────────────────┘              │
│  ┌─────────────────┐  ┌─────────────────┐              │
│  │   Microsoft     │  │     Teams       │              │
│  │   Intune        │  │                 │              │
│  └─────────────────┘  └─────────────────┘              │
└─────────────────────────────────────────────────────────┘
                              │
                              │ Azure AD Connect
                              │
┌─────────────────────────────────────────────────────────┐
│                    Azure Cloud                          │
│  ┌─────────────────┐  ┌─────────────────┐              │
│  │   Azure VMs     │  │   Azure AD      │              │
│  │ (Windows Server)│  │                 │              │
│  └─────────────────┘  └─────────────────┘              │
└─────────────────────────────────────────────────────────┘
                              │
                              │
┌─────────────────────────────────────────────────────────┐
│                 Managed Devices                         │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐       │
│  │   Windows   │ │     iOS     │ │   Android   │       │
│  │   Devices   │ │   Devices   │ │   Devices   │       │
│  └─────────────┘ └─────────────┘ └─────────────┘       │
└─────────────────────────────────────────────────────────┘
```

## Tools and Technologies Used

### Microsoft 365 Services
- Exchange Online
- SharePoint Online
- Microsoft Teams
- OneDrive for Business
- Microsoft Intune
- Power Platform

### Azure Services
- Azure Active Directory
- Azure Virtual Machines
- Azure AD Connect
- Azure Monitor

### Administrative Tools
- Microsoft 365 Admin Center
- Exchange Admin Center
- Intune Admin Console
- Azure Portal
- PowerShell (AzureAD, MSOnline, ExchangeOnline modules)

## Troubleshooting Documentation

### Common Issues Encountered and Resolved

1. **Hybrid Mail Flow Issues**
   - Problem: Emails not flowing between on-premises and cloud
   - Solution: Reconfigured send/receive connectors and verified MX records

2. **Device Enrollment Failures**
   - Problem: iOS devices failing to enroll in Intune
   - Solution: Updated Apple Push Certificate and enrollment profiles

3. **Azure AD Sync Errors**
   - Problem: Directory synchronization failures
   - Solution: Resolved UPN conflicts and duplicate attribute issues

4. **Teams Audio/Video Issues**
   - Problem: Poor call quality in Teams meetings
   - Solution: Optimized network QoS policies and updated Teams client

## Next Steps and Recommendations

### Areas for Further Development
- [ ] Implement Microsoft Defender for Office 365
- [ ] Configure Advanced Threat Protection
- [ ] Deploy Windows Autopilot for device provisioning
- [ ] Implement Zero Trust architecture
- [ ] Explore Microsoft Viva suite integration

### Best Practices Learned
- Regular backup of configuration settings
- Implement change management procedures
- Monitor service health and usage analytics
- Maintain documentation of all configurations
- Test changes in development environment first

## Resources and References

- [Microsoft 365 Documentation](https://docs.microsoft.com/en-us/microsoft-365/)
- [Azure Documentation](https://docs.microsoft.com/en-us/azure/)
- [Microsoft Tech Community](https://techcommunity.microsoft.com/)
- [Microsoft Learn Training Paths](https://docs.microsoft.com/en-us/learn/)

---

**Lab Completion Date**: January 2026  
**Environment**: Microsoft 365 Developer Tenant + Azure Subscription  
**Duration**: Ongoing hands-on practice and skill development