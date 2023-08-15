# Desktop Virtualization
- VDI: Virtual Desktop Infrastructure
- Use Case: remotely access virtual machines via a connection broker
- Clint/Server Architecture: VDI is deployed in on-prem or on the cloud
- Example: Citrix, Azure Virtual Desktop


For example, you only need a HTML5 compliant browser to connect to a virtual desktop hosted in Azure.

# Security improvements for a Azure Virtual Desktop
- Centralize IAM with Azure AD
- MFA
- RBAC
- Losing confidential data due to theft is reduced
- User sessions are isolated
- AVD uses a reverse connect protocol which is more secure than RDP

Risk: session hosts open inbound ports to VMs

# License requirement
- a Windows or Microsoft 365 license
- a Microsoft Remote Desktop Services (RDS) Client Access License (CAL)
