# Entra IAM Project

**Author:** [ward-vt](https://github.com/ward-vt)  
**Platform:** Microsoft Entra ID (Azure Active Directory)  
**Tenant:** GardaxWoven (`taloriam.onmicrosoft.com`)  
**Date Completed:** June 2026

---

## Project Overview

This project demonstrates the end-to-end build of an Identity and Access Management (IAM) system using Microsoft Entra ID — the industry standard IAM platform used in enterprise environments. Starting from account creation, a fully functional IAM environment was built from the ground up including users, groups, role-based access control, app registrations, and security policies.

---

## Tools & Platforms Used

- Microsoft Azure Portal (`portal.azure.com`)
- Microsoft Entra Admin Center (`entra.microsoft.com`)
- Microsoft Entra External ID (Free Tier)
- Microsoft Entra ID — Role Based Access Control (RBAC)
- Microsoft Graph API

---

## Project Phases

### Phase 1 — Tenant Creation
Created a new Microsoft Entra External ID tenant named **GardaxWoven** with the domain `taloriam.onmicrosoft.com`. This tenant serves as an isolated environment for the IAM project, separate from any personal or default directories.

**Key concepts demonstrated:**
- Tenant types (Workforce vs External vs Governed Workforce)
- Organizational domain naming
- Resource group creation and management
- Azure subscription association

**Screenshots:**
- Tenant type selection page
- Configuration page (org name, domain, region)
- Validation passed summary
- Tenant creation success confirmation
- GardaxWoven Overview — first access

---

### Phase 2 — User Creation
Created three users representing different roles within the organization, demonstrating how identities are provisioned in an enterprise IAM environment.

| User | Username | Job Title | Department |
|---|---|---|---|
| Alex Turner | alexturner@taloriam.onmicrosoft.com | IT Administrator | IT |
| Jordan Mills | jordanmills@taloriam.onmicrosoft.com | Sales Representative | Sales |
| Morgan Hayes | morganhayes@taloriam.onmicrosoft.com | IT Manager | IT |

**Key concepts demonstrated:**
- User principal name (UPN) structure
- User properties (identity, job info, department)
- Difference between required vs optional fields
- Member vs Guest user types
- Account enablement and password management

**Screenshots:**
- Create new user — Basics tab
- Create new user — Properties tab
- Create new user — Assignments tab (empty)
- Review + create summary
- Users list showing all created users

---

### Phase 3 — Group Creation
Created two Security groups to organize users by department. Groups are foundational to IAM as they allow permissions and policies to be applied at scale rather than individually.

| Group | Type | Members |
|---|---|---|
| IT Department | Security — Assigned | Alex Turner, Morgan Hayes |
| Sales Department | Security — Assigned | Jordan Mills |

**Key concepts demonstrated:**
- Security groups vs M365 groups
- Assigned vs Dynamic membership types
- Group-based access management
- Organizing identities by department/function

**Screenshots:**
- Groups Overview dashboard (before)
- New group creation form
- All groups list showing IT Department
- Groups Overview dashboard (after — totals updated)
- All groups list showing both departments

---

### Phase 4 — Role Based Access Control (RBAC)
Assigned built-in administrative roles to users based on their job function, following the principle of least privilege — a core Zero Trust security concept.

| User | Role Assigned | Permissions |
|---|---|---|
| Morgan Hayes | User Administrator | Create/manage users, reset passwords, manage groups |
| Alex Turner | Helpdesk Administrator | Reset passwords for non-admins, manage service requests |
| Jordan Mills | No admin role | Standard user — Sales access only |
| Ta'Lor Ward | Global Administrator | Full tenant access (tenant owner) |

**Key concepts demonstrated:**
- Principle of least privilege
- Built-in vs custom roles
- Role assignments at user level
- Privileged role awareness (Helpdesk Administrator is a privileged role)
- Separation of duties

**Screenshots:**
- Roles and administrators — All roles page
- User Administrator — Morgan Hayes assigned
- Helpdesk Administrator — Alex Turner assigned

---

### Phase 5 — App Registration
Registered an internal application to the GardaxWoven tenant, simulating how enterprise applications are connected to Entra ID for authentication and authorization.

**Application:** GardaxWoven Internal App  
**Account type:** Single tenant (GardaxWoven only)  
**API Permissions configured:**
- `User.Read` — Delegated — Sign in and read user profile
- `profile` — Delegated — View users' basic profile

**Key concepts demonstrated:**
- Application (client) ID and Directory (tenant) ID
- Single vs multi-tenant application scope
- Delegated vs application permissions
- Microsoft Graph API integration
- Consent framework (admin vs user consent)
- Foundation for SSO and Conditional Access integration

**Screenshots:**
- GardaxWoven Internal App overview (IDs visible)
- Request API permissions panel
- Configured permissions — profile and User.Read

---

### Phase 5A — Security Defaults (MFA)
Verified and documented that Security Defaults were enabled on the GardaxWoven tenant, providing baseline MFA protection for all users at no additional cost.

**Security Defaults enforce:**
- MFA registration required for all users
- MFA required for all administrator accounts
- Legacy authentication protocols blocked
- Protection against password spray and replay attacks

**Key concepts demonstrated:**
- Security Defaults vs Conditional Access policies
- Free vs premium MFA options
- Baseline identity security posture
- Microsoft's recommended security configuration

> According to Microsoft, 99.9% of account compromise attacks can be stopped by enabling MFA. Security Defaults are enabled by default on new tenants created after October 2019.

**Screenshots:**
- GardaxWoven Properties page — Security defaults section
- Security defaults panel — Enabled (recommended)

---

### Phase 5B — Audit & Sign-in Logs
Reviewed Audit logs and Sign-in logs to verify all activity was captured and the monitoring infrastructure was operational.

**Audit Logs showed:**
- Add user — Alex Turner ✅
- Add user — Jordan Mills ✅
- Add user — Morgan Hayes ✅
- All actions initiated by tenant owner
- All status: Success

**Sign-in Logs showed:**
- Active sign-in sessions from tenant owner
- Application: Azure Portal
- Status: Success
- Location and IP address captured

**Key concepts demonstrated:**
- Audit log structure and retention
- Sign-in log monitoring
- Identity activity tracking
- Evidence of administrative actions
- Foundation for SIEM integration (e.g. Microsoft Sentinel)

**Screenshots:**
- Audit logs — user creation activity
- Sign-in logs — active sessions

---

## Key IAM Concepts Demonstrated

| Concept | Where Applied |
|---|---|
| Least Privilege | RBAC role assignments |
| Identity Lifecycle | User creation and provisioning |
| Zero Trust | Security defaults, MFA enforcement |
| Separation of Duties | Different roles for IT Admin vs IT Manager |
| Access Governance | Group-based access organization |
| Audit & Accountability | Audit logs and sign-in monitoring |
| App Identity | App registration and API permissions |

---

## Free Tier Limitations Encountered

During this project the following limitations were noted on the free tier:

- **Workforce tenant creation requires a paid license** — worked around by using Entra External ID tenant type
- **M365 Developer Sandbox** (free E5) requires Visual Studio Professional/Enterprise subscription as of 2025/2026
- **Conditional Access policies** require Entra ID P1 ($6/user/month)
- **Privileged Identity Management (PIM)** requires Entra ID P2 ($9/user/month)

---

## Next Steps / Future Enhancements

- [ ] Upgrade to P1 and implement Conditional Access policies
- [ ] Configure Named Locations for geographic access restrictions
- [ ] Implement Self-Service Password Reset (SSPR)
- [ ] Add custom domain name (replace onmicrosoft.com)
- [x] Configure Microsoft Sentinel for SIEM integration (Audit Logs connected; see [Microsoft-Sentinel-SIEM-Lab](https://github.com/ward-vt/Microsoft-Sentinel-SIEM-Lab))
- [ ] Implement Privileged Identity Management (PIM) with P2 license
- [ ] Add dynamic group membership rules
- [ ] Configure Access Reviews

---

## References

- [Microsoft Entra ID Documentation](https://learn.microsoft.com/en-us/entra/identity/)
- [Microsoft Entra Admin Center](https://entra.microsoft.com)
- [Security Defaults in Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/fundamentals/security-defaults)
- [Microsoft Graph API](https://learn.microsoft.com/en-us/graph/overview)
- [Entra ID Built-in Roles](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/permissions-reference)
