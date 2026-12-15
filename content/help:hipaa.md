---
title: "HIPAA configuration"
emoji: null
description: "Learn about how to make your Notion workspace HIPAA compliant, and how to enable HIPAA compliance."
url: "https://www.notion.com/help/hipaa"
key: "help:hipaa"
coverImage: null
category: "Settings & preferences"
categoryKey: "category:account-settings-and-privacy"
---

The Health Insurance Portability and Accountability Act (HIPAA) is a US federal law that was enacted in 1996 that requires the protection and confidential handling of protected health information (PHI) by covered entities such as healthcare providers, health plans, and healthcare clearinghouses, as well as their business associates.

This article provides users required product configurations to make their Notion workspace HIPAA compliant.

**Note:** Notion's Business Associate Agreement (BAA) governs the protection of Personal Health Information (PHI) that is stored in the Notion Service. To be eligible to sign Notion’s BAA, you must subscribe to our Enterprise Plan.

Any Beta Services are not covered by the BAA and therefore may not be used or deployed in a manner that processes protected health information.

To the extent that any language on this page and language found in the BAA conflict at any time, the BAA shall control.

## Configuring Notion for HIPAA

[HIPAA Technical Safeguard Requirements](https://www.hhs.gov/sites/default/files/ocr/privacy/hipaa/administrative/securityrule/techsafeguards.pdf)****

| **HIPAA Technical Safeguard**                                                                        | **Notion's Supporting Configurations**                                                                                                                                                                                                                                                                    |
| ---------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [Access Control](https://www.notion.com/help/hipaa#access-control)                                   | • SAML SSO                                                                                                                                                                                                                                                                                                |
| [Unique User Identification](https://www.notion.com/help/hipaa#unique-user-identification)           | • SCIM API                                                                                                                                                                                                                                                                                                |
| [Emergency Access Procedure](https://www.notion.com/help/hipaa#emergency-access-procedure)           | • Content search                                                                                                                                                                                                                                                                                          |
| [Automatic Logoff](https://www.notion.com/help/hipaa#automatic-logoff)                               | • Set custom session duration • Force logout managed users • Force password reset                                                                                                                                                                                                                         |
| [Audit Controls](https://www.notion.com/help/hipaa#audit-controls)                                   | • Audit log                                                                                                                                                                                                                                                                                               |
| [Integrity Controls](https://www.notion.com/help/hipaa#integrity-controls)                           | • Disable public page sharing • Disable guests • Disable moving or duplicating pages to other workspaces • Disable export • Disable workspace creation • Disable or allowlist third party extensions • Disable external workspace access • Page permissions and locking • Version history and restoration |
| [Person or Entity Authentication](https://www.notion.com/help/hipaa#person-or-entity-authentication) | • Disable profile changes • Domain management • Disable guests • Suspend or delete a managed user account • Disable managed user account deletion                                                                                                                                                         |
| [Data Retention & Disposal](https://www.notion.com/help/hipaa#data-retention-&-disposal)             | • Custom data retention settings                                                                                                                                                                                                                                                                          |
| [Transmission Security](https://www.notion.com/help/hipaa#transmission-security)                     | • Encryption at rest • Encryption in transit                                                                                                                                                                                                                                                              |

### Access Control

HIPAA Technical Safeguard Reuirements

Implement technical policies and procedures for electronic information systems that maintain electronic protected health information to allow access only to those persons or software programs that have been granted access rights.

Notion’s SAML SSO is built upon the SAML 2.0 standard, connecting your Identity Provider (IdP) and workspace(s) for an easier, more secure login experience. Notion supports official configurations for SAML SSO with [multiple providers.](https://www.notion.com/help/set-up-identity-provider-for-saml-sso) ​

To get started using SAML SSO with Notion, you'll need to complete the following steps: ​

* **Verify domain(s):*****&#x20;***&#x54;o use advanced security features, you must [verify ownership](https://www.notion.com/help/domain-management) of your email domain.

* **Enable SAML SSO:*****&#x20;***&#x54;his will toggle the feature on and complete the [SSO configuration.](https://www.notion.com/help/saml-sso-configuration)

* **Enforce SAML SSO:*****&#x20;***&#x4F;nce SAML SSO is enabled for the first time, the default login method will be set to `Any method`, meaning that users have the option of logging in via SAML or their normal login method. By setting this to `Only SAML SSO`, this [enforces SAML](https://www.notion.com/help/saml-sso-configuration#enforce-saml-sso) as the login method for your workspace for managed users with verified company emails.

* **Link additional workspaces:*****&#x20;***&#x49;f you have more than one workspace you’d like to configure with SSO, you can do so by reaching out to email protected.

Once properly configured, any members signing into your workspace(s) will need to use the verified domain and will need to be authenticated through your identity provider. In the event of an IdP or SAML SSO failure, certain users can bypass SAML SSO by logging in with their email and password credentials to disable or update the configuration. If SAML is managed at the organization level, only organization owners can bypass; if managed at the workspace level, only workspace owners can bypass.

### Unique User Identification

HIPAA Technical Safeguard Requirement

Assign a unique name and/or number for identifying and tracking user identity.

Notion has a SCIM API which can be used to provision, manage, and de-provision members and groups. Workspace owners can find the required API key by referring to the [SCIM provisioning help article](https://www.notion.com/help/provision-users-and-groups-with-scim#how-to-set-up-provisioning-with-scim). A separate token is required per workspace managed via SCIM.

### Emergency Access Procedure

HIPAA Technical Safeguard Requirement

Establish (and implement as needed) procedures for obtaining necessary electronic protected health information during an emergency.

Content search provides workspace owners with visibility into workspace content to improve governance of the workspace and resolve page access issues. Content search allows you to: ​

* View who has access to a page

* Modify the [permissions ](https://www.notion.com/help/sharing-and-permissions)of a page

* Discover and [re-assign](https://www.notion.com/help/transfer-content-deprovisioned-user) abandoned pages from former employees

You can export a Notion page, database, or entire workspace at any time.

### Automatic Logoff

HIPAA Technical Safeguard Requirement

Implement electronic procedures that terminate an electronic session after a predetermined time of inactivity.

Workspace owners have several ways to [manage the users](https://www.notion.com/help/managed-users-dashboard) within their domain:**&#x20;**&#x200B;

* **Set custom session duration:** Default session duration is 180 days, customizable from 1 hour to 180 days.

* **Force logout managed users:** Force logout for an individual user or all users at once.

* **Force password reset:** Force password reset for an individual user or all users at once.

If you de-provision a user via SCIM, they will be removed from the workspace and their session will be terminated.

### Audit Controls

HIPAA Technical Safeguard Requirement

Implement hardware, software, and/or procedural mechanisms that record and examine activity in information systems that contain or use electronic protected health information.

Workspace owners have access to an [audit log](https://www.notion.com/help/audit-log). This gives an overview of a large range of events that have occurred in the workspace. ​

Audit logs give you information about events that happen across your organization’s workspaces, as well as who took specific actions and when.

* The workspace audit log can be [exported](https://www.notion.com/help/audit-log#export-your-audit-log).

* Audit logs can be integrated with [SIEM providers.](https://www.notion.com/help/add-security-and-compliance-integrations)

* Enterprise customers can also utilize our [Data Loss Prevention (DLP) partner connections](https://www.notion.com/help/add-security-and-compliance-integrations) to discover, classify, and protect sensitive data in Notion.

### Integrity Controls

HIPAA Technical Safeguard Requirement

Implement policies and procedures to protect electronic protected health information from improper alteration or destruction. ​

Implement electronic mechanisms to corroborate that electronic protected health information has not been altered or destroyed in an unauthorized manner. ​

Implement security measures to ensure that electronically transmitted electronic protected health information is not improperly modified without detection until disposed of.

* ****[Disable public page sharing](https://www.notion.com/help/sharing-and-permissions)**:** This will disable the Share to web option in the Share menu on every page in this workspace. ​

* ****[Disable guests](https://www.notion.com/help/add-members-admins-guests-and-groups)**:** This prevents anyone from inviting people outside the workspace to any page. You don’t need to use this control if you’d like to invite guests as needed, but note that Notion may not be used to communicate with patients, plan members, or their families and employers. If you need to enable guests, we recommend turning on [guest requests](https://www.notion.com/help/add-members-admins-guests-and-groups#request-to-add-a-guest). This implements an approval process so that you can have guests in your workspace while ensuring HIPAA compliance. ​

* ****[Disable moving or duplicating pages to other workspaces](https://www.notion.com/help/workspace-settings#workspace-security)**:&#x20;**&#x54;his prevents anyone from moving or duplicating pages to other workspaces via the Move To or Duplicate action. ​

* ****[Disable export](https://www.notion.com/help/workspace-settings#workspace-security)**:** This prevents anyone from exporting as Markdown, CSV, or PDF. ​

* ****[Disable workspace creation](https://www.notion.com/help/domain-management#customize-permissions-for-workspace-creation-using-your-domain)**:** This prevents anyone from creating new workspace(s) without approval. ​

* ****[Disable or allowlist third party extensions](https://www.notion.com/help/enterprise-connection-settings)**:** This prevents anyone from adding non-approved 3rd party extensions to your Notion workspace. ​

* ****[Disable external workspace access](https://www.notion.com/help/managed-users-dashboard)**:** This prevents managed users from joining or accessing external workspace outside of your organization. ​

* Page permissions and locking: Using [page permissions](https://www.notion.com/help/sharing-and-permissions) and [page locking](https://www.notion.com/help/collaborate-within-a-workspace#lock-pages-and-databases) to prevent accidental edits to pages and databases. ​

* Utilizing [version history and restoration](https://www.notion.com/help/duplicate-delete-and-restore-content) to ensure accidental edits to pages or databases can be reverted, maintaining the integrity ofWorkspace information.

### Person or Entity Authentication

HIPAA Technical Safeguard Requirement

Implement procedures to verify that a person or entity seeking access to electronic protected health information is the one claimed.

* ****[Disable profile changes](https://www.notion.com/help/managed-users-dashboard)**:** This prevents managed users from changing their own profile information to avoid impersonations.

* ****[Domain management](https://www.notion.com/help/domain-management)**:** Domain refers to the email address domain associated with a Notion account. Domain verification allows workspace owners to claim ownership over a domain, which will unlock domain management settings. ​

* ****[Disable guests:](https://www.notion.com/help/add-members-admins-guests-and-groups) This prevents anyone from inviting people outside the workspace to any page. You don’t need to use this control if you’d like to invite guests as needed, but note that Notion may not be used to communicate with patients, plan members, or their families and employers. If you need to enable guests, we recommend turning on [guest requests](https://www.notion.com/help/add-members-admins-guests-and-groups#request-to-add-a-guest). This implements an approval process so that you can have guests in your workspace while ensuring HIPAA compliance. ​

* ****[Suspend or delete a managed user account:](https://www.notion.com/help/managed-users-dashboard)**&#x20;**&#x53;uspend or delete managed user accounts from the user management dashboard. ​

* ****[Disable managed user account deletion](https://www.notion.com/help/managed-users-dashboard)**:** Prevent managed users from deleting their accounts on their own.

### Data Retention & Disposal

HIPAA Technical Safeguard Requirement

Implement policies and procedures to address the final disposition of electronic PHI and/or the hardware or electronic media on which it is stored.

Custom data retention settings allow workspace owners to have control over when users’ pages are deleted from Trash, and how long they can be retained for afterwards. ​

See [Back up your data](https://www.notion.com/help/back-up-your-data) for how Notion handles backups and restores.

### Transmission Security

HIPAA Technical Safeguard Requirement

Implement technical security measures to guard against unauthorized access to electronic protected health information that is being transmitted over an electronic communications network.

Implement a mechanism to encrypt electronic protected health information whenever deemed appropriate.

* **Encryption at rest:** Customer data is encrypted at rest using AES-256. Customer data is encrypted when on Notion’s internal networks, at rest in Cloud storage, database tables, and backups. ​

* **Encryption in transit:** Data sent in-transit is encrypted using TLS v1.2 or greater.

## Notion Calendar

The configurations listed above cover your use of Notion Calendar. When you use Notion Calendar with a workspace covered by Notion's BAA, your use of Notion Calendar is covered by that BAA. HIPAA compliance for the underlying third-party calendar service you connect to Notion Calendar (e.g. [Google Workspace](https://support.google.com/a/answer/3407054) or [Outlook](https://learn.microsoft.com/en-us/compliance/regulatory/offering-hipaa-hitech)) is subject to the terms between you, the Customer, and that provider.

## Enable HIPAA compliance

To enable HIPAA compliance for your workspace:

1. Go to `Settings` in your sidebar → `Workspace settings` → `HIPAA compliance` → `Activate`.

2. A window will appear where you can read the full signed BAA before you select `Accept`.

3. Once you’ve accepted, you’ll see confirmation that HIPAA compliance has been enabled. You’ll also receive an email confirming that your workspace has accepted the HIPAA BAA.

![hc: enable hipaa compliance](https://images.ctfassets.net/spoqsaf9291f/3mkbQYqlPCAEbonhfryvRf/922ca807600ca1fb73dcf068384d7917/Group_96__1_.png)

## Deactivate HIPAA compliance

If you’d like to turn off HIPAA compliance for your workspace:

1. Go to `Settings` in your sidebar → `Workspace settings` → `HIPAA compliance` → `Deactivate`.

2. In the window that appears, select `Disable`.

3. Once you’ve accepted, you’ll see confirmation that HIPAA compliance has been disabled. This means your workspace is no longer covered by Notion's BAA, and you should not store PHI in your Notion workspace. You’ll also receive a confirmation email.


## FAQs

### What is the cost of enabling HIPAA compliance?

HIPAA compliance is available free of charge to customers on the Enterprise plan.\
\
Customers must agree to Notion's Business Associate Agreement and utilize Notion in a manner that complies with HIPAA, the BAA, and the HIPAA Product Configuration Guide.


### What are the product limitations of enabling HIPAA compliance?

* Notion may not be used to communicate with patients, plan members, or their families or employers.

* Users *may not* include PHI in any of the following fields or functionality:

  * Workspace or organization names

  * Teamspace names

  * File names

  * Account/user profile

  * Name of user groups

* Support requests and attachments to a support request must not include any PHI.

* Any Beta Services are not covered by the BAA and therefore may not be used or deployed in a manner that processes protected health information.


### Will connections still be available?

Yes, previously enabled apps will remain enabled. Admins should review existing connections used to ensure they are compliant. Admins can choose to disable the addition of new connections that are not allowlisted.
