# What's Changing in Microsoft 365? A Guide to Feature Deprecations and Upcoming Enhancements

Join us in this blog as we explore the dynamic world of Microsoft 365. 🌟 We’ll shed light on the features and products that are undergoing transformations or bidding farewell. Whether you’re a system administrator 🧑‍💻 managing the Microsoft 365 environment or an avid user 🙋‍♂️ staying ahead of the curve, this blog will provide invaluable insights and actionable recommendations.

🚀Discover the **key changes, deprecations,** and **end-of-support** scenarios that require your attention. From deprecated features to configuration modifications and essential upgrade plans, we’ve got you covered! Make informed decisions and ensure a smooth transition. ⚡️

**_Note:_** **_Interested in exploring past month’s features and deprecations?_** _Look no further! You can find a comprehensive history of all the changes in our_ [**_GitHub_**](https://github.com/admindroid-community/Microsoft365-Upcoming-Deprecations-and-Changes/blob/main/Microsoft%20365-%20Upcoming%20Changes%20and%20End-of-Support%20Milestones.md) _repository._

With November wrapping up and December on the horizon, it’s time to revisit the standout November Ignite updates. Microsoft shipped six major updates that hint at the powerful capabilities coming next:

*   [Improved Baseline Security Mode in Microsoft 365](https://blog.admindroid.com/baseline-security-mode-in-microsoft-365/) – Microsoft introduces 24 new security settings, expanded workload support, and a new Applications category in BSM, along with enhanced dashboards, reports, regulatory mapping, and Multi-Geo views.
*   [Microsoft Entra Replaces the MemberOf Rule Operator with MemberOf Next](https://blog.admindroid.com/microsoft-introduces-memberof-next-for-dynamic-membership-rules/) – MemberOf Next replaces the retired MemberOf operator with improved scalability and twice-daily membership updates, while Transitive Reports To extends dynamic membership across the entire reporting hierarchy. Both features are in Public Preview.
*   [Microsoft Teams Channels Get Backup and Restore Support](https://blog.admindroid.com/restore-teams-channel-with-microsoft-365-backup/) – Microsoft 365 Backup is expanding to Teams channels, enabling organizations to recover channel data and associated SharePoint content.
*   [Multi-Tenant Management in Microsoft 365 Admin Center](https://blog.admindroid.com/multi-tenant-management-in-microsoft-365-admin-center/) – Admins can now manage multiple tenants directly from the Microsoft 365 admin center. The experience enables them to switch between tenants, govern AI agents, manage configurations, and analyze AI costs from a centralized location.
*   [Tenant-Level Version Trimming Is SPO](https://techcommunity.microsoft.com/blog/spblog/microsoft-365-copilot-and-ai-agent-readiness-and-resiliency-with-sharepoint-cont/4573034) – Microsoft is introducing Tenant-Level Version Trimming in SharePoint Online, now available in Public Preview. This feature allows admins to trim file versions across all eligible sites within their tenant at once.

Now, let’s shift gears and dive into what’s coming next!

## Microsoft 365 Upcoming Changes and Deprecations List:

Here is a list of changes categorized by month and year:

*   December 2026 (Retirements: 10, New Features: 9, Enhancements: 6, Existing Functionality Changes: 4, Action Needed: 4)
*   Jan 2027 (Retirements: 10, New Features: 5, Enhancements: 1, Existing Functionality Changes: 1, Action Needed: 2)
*   Feb 2027 (Attention Needed: 7)
*   Mar 2027 (Attention Needed: 9)
*   Q2 2027 (Attention Needed: 10)
*   Q3 2027 (Attention Needed: 1)
*   Q4 2027 (Attention Needed: 3)

## December 2026

Retirements: 10 | New Features: 9 | Enhancements: 6| Existing Functionality Changes: 4 | Action Needed: 4

## Retirements  
Early-Dec 2026 - Retirement of Data Risk Graph in Insider Risk Management

Microsoft is retiring the Data Risk Graph in Insider Risk Management and shifting investigations toward other built-in investigation experiences. The Data Risk Graph currently provides a visual view of relationships between users, data, alerts, and related activities.

After its retirement, admins can use Activity Explorer, Content Explorer, and User Activity experiences to investigate risk indicators and related activities in greater detail.

**_Ref:_** [https://admin.cloud.microsoft/#/MessageCenter/:/messages/MC1481317](https://admin.cloud.microsoft/#/MessageCenter/:/messages/MC1481317)

### Early-Dec 2026 – Retirement of Legacy Compatibility Settings in Microsoft Word

Microsoft is gradually phasing out certain compatibility options in the Word desktop application for documents saved in Compatibility Mode. The rollout will begin on Windows in early December 2026, followed by Mac in early January 2027. Affected documents may experience layout changes, including text reflow, spacing adjustments, changes in page count, or images and shapes moving to different pages.

**Solution:** Export important documents as PDF before the change to preserve their current appearance.

**_Ref_**: [https://admin.cloud.microsoft/?#/MessageCenter/:/messages/MC1551147](https://admin.cloud.microsoft/?utm_source=chatgpt.com#/MessageCenter/:/messages/MC1551147)

### Early-Dec 2026 – Retirement of Off-Network Invitations in Teams Free

Currently, users can invite external participants through email or chat links to create free Teams accounts and join conversations. Microsoft is retiring this invitation experience. Existing Teams Free users can continue collaborating, but users will no longer be able to invite external participants through email or chat links.

**Solution:** Recipients without a Teams account can create a Teams Free account independently or join an existing team as guests.

**_Ref_**: [https://admin.cloud.microsoft/?ref=MessageCenter/:/messages/MC1546409](https://admin.cloud.microsoft/?ref=MessageCenter%2F%3A%2Fmessages%2FMC1546409&utm_source=chatgpt.com)

### Dec 2026 – Credential Parameter Retirement in Exchange Online PowerShell

Exchange Online PowerShell is deprecating the _\-Credential_ parameter as it relies on the legacy ROPC authentication flow that does not support MFA or Conditional Access. This change applies to both the _Connect-ExchangeOnline_ and _Connect-IppsSession_ cmdlets.

**Solution:** Move to secure authentication methods such as _interactive sign-in,_ _app-only authentication_, or _managed identity authentication_ when connecting to Exchange Online PowerShell.

**_Ref:_** [https://techcommunity.microsoft.com/blog/exchange/deprecation-of-the–credential-parameter-in-exchange-online-powershell/4494584](https://techcommunity.microsoft.com/blog/exchange/deprecation-of-the%E2%80%93credential-parameter-in-exchange-online-powershell/4494584)

### Dec 4, 2026 – Retirement of Project Usage Report in Microsoft 365 Admin Center

The Project usage report in the Microsoft 365 admin center provides insights into active users across the Project desktop client, Project Online, and Project for the web. As Microsoft retires Project Online and Project for the web, this report will also be retired on December 4, 2026.

**Note:** This change applies only to the Project usage report. The Project desktop client will remain supported under its published lifecycle, and its features, support, and project files will not be affected.

**Solution:** Export any Project usage data you want to retain.

**_Ref_**: [https://admin.cloud.microsoft/?#/MessageCenter/:/messages/MC1539001](https://admin.cloud.microsoft/?utm_source=chatgpt.com#/MessageCenter/:/messages/MC1539001)

### Dec 7, 2026 – Retirement of the Legacy Live Event Creation Option in Viva Engage

Microsoft is retiring the legacy live event creation option in Viva Engage. Starting December 7, 2026, users will no longer be able to create events using the legacy option. However, existing event types, including Broadcast events (Teams town hall), Meeting events (Teams webinar), and Async events, will remain available.

**Solution:** Encourage organizers to use the updated Viva Engage events experience for creating new and upcoming events.

**_Ref_**: [https://admin.cloud.microsoft/?#/MessageCenter/:/messages/MC1552394](https://admin.cloud.microsoft/?utm_source=chatgpt.com#/MessageCenter/:/messages/MC1552394)

### Dec 7, 2026 – Retirement of Select DSPM Partner Integrations in Microsoft Purview

Effective December 7, 2026, Microsoft will retire the public preview experience for select non-Microsoft data sources in Microsoft Purview Data Security Posture Management (DSPM) through partner integrations.

The affected integrations include Varonis for Salesforce data, BigID for Databricks, Cyera for Snowflake, and OneTrust for Google Cloud Platform (GCP).

**_Ref_**: [https://admin.cloud.microsoft/?#/MessageCenter/:/messages/MC1545691](https://admin.cloud.microsoft/?utm_source=chatgpt.com#/MessageCenter/:/messages/MC1545691)

### Mid-Dec 2026 – End of Support for Microsoft Teams on iOS 17 and iPadOS 17

Microsoft Teams will end support for future builds on iOS 17 and iPadOS 17 starting mid-December 2026. Existing versions on these devices will continue to work but will no longer receive support.

**Solution:** Encourage users to upgrade to iOS 18 or later on iPhones and iPadOS 18 or later on iPads. Also, review MDM and app deployment policies to ensure affected devices are allowed to upgrade.

**_Ref:_** [https://admin.cloud.microsoft/?#/MessageCenter/:/messages/MC1556088](https://admin.cloud.microsoft/?utm_source=chatgpt.com#/MessageCenter/:/messages/MC1556088)

### Dec 16, 2026 - Microsoft 365 Companion Apps Will Reach End of Life

Microsoft is retiring the Microsoft 365 companion apps for Calendar, People, and Files. These taskbar-integrated apps will no longer be supported or functional after December 16, 2026.

Microsoft has already stopped providing updates and fixes, including security updates, and is phasing out their automatic installation.

**Action required:** Admins should remove the companion apps from organizational devices before the retirement date.

**_Ref_**: [https://admin.cloud.microsoft/#/MessageCenter/:/messages/MC1474111](https://admin.cloud.microsoft/#/MessageCenter/:/messages/MC1474111)

### End of Dec 2026 – Retirement of Power BI Q&A

Microsoft is retiring the Power BI Q&A experience by the end of December 2026. Existing Q&A visuals and experiences will stop working, and Q&A Setup tools will also be retired. Organizations should transition Q&A experiences to Copilot in Power BI and use Prep Data for AI as an alternative to Q&A Setup tools.

**_Ref:_** [https://admin.cloud.microsoft/?source=applauncher&ref=MessageCenter/:/messages/MC1218421](https://admin.cloud.microsoft/?source=applauncher&ref=MessageCenter/:/messages/MC1218421)

### New Features

### Early-Dec 2026 – Hard Delete SharePoint and OneDrive Files in Microsoft Purview

Microsoft Purview Data Lifecycle Management is introducing a hard delete option in Priority Cleanup policies. This update adds a “Delete data permanently” action for supported SharePoint and OneDrive file, allowing organizations to permanently remove files even when retention policies or holds are in place. Once deleted, these files will no longer be discovered through Microsoft 365 services.

This capability will also extend to files governed by retention policies and retention labels. General availability begins in early-Dec 2026.

**_Ref_**: [https://admin.cloud.microsoft/#/MessageCenter/:/messages/MC1261587](https://admin.cloud.microsoft/?utm_source=chatgpt.com#/MessageCenter/:/messages/MC1261587)

### Early-Dec 2026 – Change the Organizer of Meetings in Microsoft Outlook For GCC High

Microsoft is introducing the “[Change organizer” option for eligible Outlook meetings](https://blog.admindroid.com/change-meeting-organizer-outlook/) and recurring meeting series. Users will be able to request that another person in their organization take over as the organizer.

The selected person must accept the request before the ownership changes. This helps keep meetings running smoothly during role changes, employee leave, and offboarding. The feature is expected to roll out by early-Nov 2026 for GCC high environment.

**_Ref_**: [https://admin.cloud.microsoft/#/MessageCenter/:/messages/MC1472028](https://admin.cloud.microsoft/?utm_source=chatgpt.com#/MessageCenter/:/messages/MC1472028)

### Dec 2026 - Retention-Aware Version Cleanup for OneDrive and SharePoint

SharePoint and compliance admins can now enable version cleanup for OneDrive and SharePoint files, even when retention policies are active. This helps reduce storage usage by removing older file versions while keeping content protected by legal holds and records requirements intact.

**_Ref_**: [https://www.microsoft.com/en-in/microsoft-365/roadmap?id=575284](https://www.microsoft.com/en-in/microsoft-365/roadmap?id=575284)

### Dec 2026 – Microsoft Purview Adaptive Scopes to Support Inactive and Soft-Deleted Users

Microsoft Purview introduces lifecycle status evaluation controls for adaptive scopes. By default, newly created adaptive scopes will evaluate only active recipients and site owners. However, administrators will now have the option to include inactive and soft-deleted users when determining adaptive scope membership. It provides greater flexibility in managing retention and compliance policies.

**_Ref_**: [https://admin.cloud.microsoft/?#/MessageCenter/:/messages/MC1450128](https://admin.cloud.microsoft/?utm_source=chatgpt.com#/MessageCenter/:/messages/MC1450128)

### Dec 2026 – Microsoft Teams Introduces Separate Attendance Report Policy for Events

Microsoft Teams is introducing a dedicated attendance and engagement report policy for Teams events, such as webinars and town halls, separating their controls from Teams meetings. This allows administrators to grant event organizers access to event attendance and engagement reports while separately controlling access to Teams meeting reports.

**_Ref:_** [https://www.microsoft.com/en-in/microsoft-365/roadmap?id=567466](https://www.microsoft.com/en-in/microsoft-365/roadmap?id=567466)

### Dec 2026 - Microsoft Purview DLP Introduces Granular Access to Device Management

Microsoft Purview DLP is adding a new View-Only Device Management role to give users read-only access to the Devices page. Users assigned this role can check device onboarding status, search devices, view configurations, and export device details without making changes. This allows admins to give auditors and security analysts the visibility they need without assigning broad administrative roles. Existing admin permissions remain unchanged.

**_Ref_**: [https://www.microsoft.com/en-us/microsoft-365/roadmap?filters=&searchterms=577187](https://www.microsoft.com/en-us/microsoft-365/roadmap?filters=&searchterms=577187)

### Mid-Dec 2026 – New Policy to Control Recording and Transcription in Microsoft Teams

Microsoft Teams is introducing a new meeting policy that allows administrators to control who can start recordings and transcriptions. The “Who can record and transcribe” policy will offer two configuration options: “Organizers and co-organizers", or “Organizers, co-organizers, and presenters. Additionally, administrators can control whether meeting organizers are allowed to modify this setting. The feature is expected to roll out to Targeted Release by mid-December 2026.

**_Ref_**: [https://admin.cloud.microsoft/?ref=MessageCenter/:/messages/MC1560924](https://admin.cloud.microsoft/?ref=MessageCenter%2F%3A%2Fmessages%2FMC1560924&utm_source=chatgpt.com)

### Mid-Dec 2026 - Impersonation Protection in Microsoft Teams

Microsoft Teams is introducing Impersonation Protection to help users spot potential impersonation attempts. The feature will display warning messages and risk indicators when suspicious identities are detected, helping users identify potentially fraudulent interactions before engaging with them.

**_Ref_**: [https://admin.cloud.microsoft/?ref=MessageCenter/:/messages/MC1530613](https://admin.cloud.microsoft/?ref=MessageCenter/:/messages/MC1530613)

### End of Dec 2026 – Personal Message Reminders for Teams Chats and Channels

Microsoft Teams is introducing personal message reminders, allowing users to create and manage reminders directly from chat and channel messages. Users will be able to create, update, complete, and delete reminders, as well as track them through a dedicated Reminders view and receive notifications when they are due. These reminders will remain private to individual users and retain the context of the original message.

Also, the feature will be enabled by default and will respect existing Teams notification settings.

**_Ref_**: [https://admin.cloud.microsoft/#/MessageCenter/:/messages/MC1470887](https://admin.cloud.microsoft/#/MessageCenter/:/messages/MC1470887)

### Enhancements

### Early-Dec 2026 – Permission Changes for Select App Governance Entra Roles

Microsoft Defender for Cloud Apps is aligning App Governance permissions with the Unified RBAC model in Microsoft Defender XDR. Users assigned to the Cloud App Security Administrator role will gain permission to manage App Governance policies. Also, the Compliance Administrator and Compliance Data Administrator roles will no longer be able to manage App Governance settings.

Custom roles configured through Defender XDR Unified RBAC will receive access based on their assigned permissions.

**_Ref_**: [https://admin.cloud.microsoft/?utm\_source=chatgpt.com&ref=MessageCenter/:/messages/MC1479503](https://admin.cloud.microsoft/?utm_source=chatgpt.com&ref=MessageCenter/:/messages/MC1479503)

### Early-Dec 2026 – More Control Over Weaponizable File Protection in Teams

Currently, admins can only enable or disable Weaponizable File Protection in Teams, while Microsoft manages the default blocked file extensions. With this update, admins will be able to customize blocked file extensions based on their organization's security requirements. They can also restore Microsoft's recommended default list to receive automatic updates.

**_Ref_**: [https://admin.cloud.microsoft/?ref=MessageCenter/:/messages/MC1509801](https://admin.cloud.microsoft/?ref=MessageCenter%2F%3A%2Fmessages%2FMC1509801&utm_source=chatgpt.com)

### Early-Dec 2026 – Update to Default Blocked File Types in OwaMailboxPolicy

Microsoft is adding the .msix and .msixbundle file formats to the restricted attachment list in Outlook on the web and the new Outlook for Windows. These formats will be blocked by both default and custom OWA Mailbox policies across the tenant, providing additional protection against potentially malicious email attachments.

**_Ref:_** [https://admin.cloud.microsoft/?ref=MessageCenter/:/messages/MC1488841](https://admin.cloud.microsoft/?ref=MessageCenter%2F%3A%2Fmessages%2FMC1488841&utm_source=chatgpt.com)

### December 2026 – Custom Retention for Message Trace Logs in Exchange Online

Starting in December 2026, organizations will be able to select how long Message Trace data is retained by choosing from a set of predefined retention periods. This enhancement gives admins greater flexibility to align log retention with their compliance, audit, and operational requirements.

**_Ref:_** [https://www.microsoft.com/en-in/microsoft-365/roadmap?id=542929](https://www.microsoft.com/en-in/microsoft-365/roadmap?id=542929)

### Mid-Dec 2026 – Enhancements to Registration Capacity for Town Halls in Microsoft Teams

Microsoft Teams is increasing registration limits for town halls and webinars based on attendee capacity, supporting up to 20,000 registrations per event. Teams Enterprise users can allow up to 3,000 registrations, while users with Attendee Capacity Packs can support up to 20,000. No admin policy changes are required, but the appropriate license and event policy must be in place.

**_Ref_**: [https://admin.cloud.microsoft/?ref=MessageCenter/:/messages/MC1557760](https://admin.cloud.microsoft/?ref=MessageCenter%2F%3A%2Fmessages%2FMC1557760&utm_source=chatgpt.com)

### Mid-Dec 2026 – Auto-Labelling Support for Legacy Microsoft Office File Formats

Microsoft is adding support for legacy Microsoft Office file formats in auto-labelling. Admins can use auto-labelling to automatically evaluate and assign labels to legacy Word (.doc), Excel (.xls), and PowerPoint (.ppt) files stored in SharePoint and OneDrive. Existing policies will need minor updates to process these file formats. General availability is expected by mid-December 2026.

**_Ref_**: [https://admin.cloud.microsoft/?ref=MessageCenter/:/messages/MC1530948](https://admin.cloud.microsoft/?ref=MessageCenter%2F%3A%2Fmessages%2FMC1530948&utm_source=chatgpt.com)

### Existing Functionality Changes

### Early Dec 2026 – Automatic Recording and Transcription Options Align with Admin Policies in Teams

Microsoft Teams is updating the Record and transcribe automatically setting in Meeting options to display only the recording and transcription choices permitted by the organizer's assigned meeting policies. This will help avoid confusion and ensure organizers select only allowed options. Teams is also introducing a new “Record only” option, which automatically starts recording without enabling transcription.

**_Ref:_** [https://admin.cloud.microsoft/?#/MessageCenter/:/messages/MC1508234](https://admin.cloud.microsoft/?utm_source=chatgpt.com#/MessageCenter/:/messages/MC1508234)

### Early-Dec 2026 – Updated Recipient Inclusion Logic for Defender Threat Protection Policies

Microsoft Defender for Office 365 is changing how recipient conditions are evaluated in threat protection policies. Starting December 2026, policies with multiple recipient types (users, groups, or domains) will use “Match any (OR)” instead of “Match all (AND)” logic. New policies will adopt this logic by default, while existing policies will switch only when modified. As this change may expand policy coverage, admins should review recipient scopes before updating existing policies.

**_Ref:_** [https://admin.cloud.microsoft/?#/MessageCenter/:/messages/MC1546447](https://admin.cloud.microsoft/?utm_source=chatgpt.com#/MessageCenter/:/messages/MC1546447)

### Dec 2026 – Changes to Site Logo URL Metadata in SharePoint Search Results

Microsoft is updating how SharePoint maintains site logo URLs in search metadata. From December 2026, changes to a site's logo will no longer automatically update the SiteLogoUrl property on individual files and items. As a result, applications using this property in search results may display outdated logos. Organizations should retrieve the latest logo directly from the associated SharePoint site instead.

**_Ref_**: [https://admin.cloud.microsoft/?#/MessageCenter/:/messages/MC1556092](https://admin.cloud.microsoft/?utm_source=chatgpt.com#/MessageCenter/:/messages/MC1556092)

### Mid-Dec 2026 - Endpoint DLP Introduces a Curated File Extension List

Microsoft Purview Endpoint DLP is introducing a predefined list of supported file extensions for policy configuration. Admins will no longer be able to enter file extensions manually, helping ensure that only supported file types are included in DLP policies.

Existing policies will continue to work as configured, but admins may need to remove unsupported extensions when making future changes.

**_Ref:_** [https://admin.cloud.microsoft/#/MessageCenter/:/messages/MC1384415](https://admin.cloud.microsoft/#/MessageCenter/:/messages/MC1384415)

### Action Needed

### December 1, 2026 – Update to Permissions for Exchange Online Admin API

Microsoft is updating the permission model for Exchange Online Admin API v2.0, replacing Exchange.ManageV2 and Exchange.ManageAsAppV2 with Exchange.AdminAPI.Manage and Exchange.AdminAPI.ManageAsApp, respectively. The existing permissions will be deprecated on December 1, 2026.

**Solution:** Organizations using these permissions must update their application configurations, obtain admin consent, verify Exchange RBAC roles, and test access before the existing permissions are deprecated.

**_Ref:_** [https://admin.cloud.microsoft/?#/MessageCenter/:/messages/MC1540345](https://admin.cloud.microsoft/?utm_source=chatgpt.com#/MessageCenter/:/messages/MC1540345)

### End of Dec 2026 – Disable SMTP Auth for Basic Authentication

SMTP AUTH Basic Authentication will be disabled by default for existing tenants by Dec end, though admins can enable it if required.

**Solution:**

*   Migrate applications and devices to OAuth-based authentication.
*   Use alternatives such as High-Volume Email for Microsoft 365, Azure Communication Services for Email, or an on-premises Exchange.

**_Ref_**: [https://techcommunity.microsoft.com/blog/exchange/updated-exchange-online-smtp-auth-basic-authentication-deprecation-timeline/4489835](https://techcommunity.microsoft.com/blog/exchange/updated-exchange-online-smtp-auth-basic-authentication-deprecation-timeline/4489835)

### December 14, 2026 – Exclusion of node\_modules Folders from OneDrive Sync

The node\_modules folders contain thousands of files used in JavaScript and Node.js projects. To improve sync performance, Microsoft will exclude these folders by default from the OneDrive sync app for Windows and Mac. Admins will have a OneDrive policy option to disable this exclusion. Existing node\_modules folders that are already syncing will continue to sync.

**Action Required:** If your organization needs node\_modules folders to continue syncing, configure the appropriate OneDrive sync policies before December 14, 2026.

**_Ref_**: [https://admin.cloud.microsoft/?#/MessageCenter/:/messages/MC1558030](https://admin.cloud.microsoft/?utm_source=chatgpt.com#/MessageCenter/:/messages/MC1558030)

### Dec 31, 2026 – End of Support for Dynamics 365 Guides and Remote Assist

Dynamics 365 Guides and Dynamics 365 Remote Assist will retire on December 31, 2026. After this date, the products will no longer receive security updates, bug fixes, or technical support.

**Solution:** Customers should plan their transition early by identifying dependent users and scenarios. Explore alternative mixed reality solutions available in the [Microsoft Marketplace](https://marketplace.microsoft.com/marketplace/apps?category=mixed-reality), and consider Microsoft Teams Mobile with [spatial annotation](https://learn.microsoft.com/en-us/dynamics365/mixed-reality/remote-assist/teams-mobile-annotate) for certain remote collaboration use cases.

**_Ref:_** [https://learn.microsoft.com/en-us/lifecycle/announcements/dynamics-365-guides-remote-assist-end-of-support](https://learn.microsoft.com/en-us/lifecycle/announcements/dynamics-365-guides-remote-assist-end-of-support)

## Jan 2027

### Retirements

### Jan 2027 – Retirement of Basic Authentication for Client Submission in Exchange Online

Microsoft will disable Basic Authentication with Client Submission (SMTP AUTH) by default starting January 2027. OAuth will be the supported authentication method.

**Proactive Steps:**

*   Move applications and devices to OAuth-based authentication for SMTP AUTH.
*   If Basic Authentication is still needed, consider alternatives such as High-Volume Email for Microsoft 365, Azure Communication Services for Email, or an on-premises Exchange Server in a hybrid setup.

**_Ref:_** [https://techcommunity.microsoft.com/blog/exchange/updated-exchange-online-smtp-auth-basic-authentication-deprecation-timeline/4489835](https://techcommunity.microsoft.com/blog/exchange/updated-exchange-online-smtp-auth-basic-authentication-deprecation-timeline/4489835)

### Jan 2027 – End of Life of Standalone SharePoint Online and OneDrive for Business Plans

Microsoft is ending the lifecycle of standalone SharePoint Online Plan 1 and Plan 2 and OneDrive for Business Plan 1 and Plan 2. New customers are no longer able to purchase these standalone plans. From Jan 2027, renewals will no longer be permitted, although existing subscriptions will continue until their expiration.

**Solution:** Move to Microsoft 365 suite offerings such as Business Basic, Business Standard, Business Premium, E1, E3, or E5 for continued service availability.

**_Ref:_** [https://learn.microsoft.com/en-us/partner-center/announcements/2026-january#retirement-of-standalone-sharepoint-online-and-onedrive-for-business-plans-plan-1-and-plan-2](https://learn.microsoft.com/en-us/partner-center/announcements/2026-january#retirement-of-standalone-sharepoint-online-and-onedrive-for-business-plans-plan-1-and-plan-2)

### Jan 06, 2027 – Microsoft Purview Retires the Instances Policy Location for DLP

Microsoft Purview will retire the Instances policy location for Data Loss Prevention (DLP) on January 6, 2027. Dedicated application locations are being introduced for supported non-Microsoft applications, replacing the existing instance locations.

**Solution:** Review existing DLP and auto-labeling policies that use the Instances location and recreate them using the corresponding dedicated application locations before January 6, 2027.

**_Ref:_** [https://admin.cloud.microsoft/?ref=MessageCenter/:/messages/MC1429010](https://admin.cloud.microsoft/?ref=MessageCenter/:/messages/MC1429010)

### Mid-Jan 2027 - Teams Retention Policies Will No Longer Cover Copilot Interactions

Microsoft is changing how legacy Teams retention policies handle Copilot data. From Mid-Jan 2027, these policies will retain only Teams content and will no longer apply to Microsoft 365 Copilot interactions. Organizations that need to retain Copilot data must configure separate retention settings for the Copilot workload.

**_Ref:_** [https://admin.cloud.microsoft/#/MessageCenter/:/messages/MC1481313](https://admin.cloud.microsoft/#/MessageCenter/:/messages/MC1481313)

### Mid-Jan 2027 – Retirement of Standalone Copilot Experience in Power BI

Microsoft is consolidating its AI capabilities in Power BI around the Microsoft 365 Copilot experience. As part of this change, the standalone Copilot experience will be discontinued across Power BI web, mobile, Teams, and workspace apps. Related access controls and configuration options will also be retired.

**Solution:** Move to Microsoft 365 Copilot, which will be enabled by default in Power BI starting December 8, 2026.

**_Ref:_** [https://admin.cloud.microsoft/?#/MessageCenter/:/messages/MC1546429](https://admin.cloud.microsoft/?utm_source=chatgpt.com#/MessageCenter/:/messages/MC1546429)

### New Features

### Jan 2027 – Two Presenters Can Share Screens Simultaneously in Microsoft Teams Meetings

Microsoft Teams is expanding meeting screen-sharing capabilities to support two presenters at the same time. Instead of limiting meetings to a single shared screen or window, two presenters will be able to share their content simultaneously, allowing participants to view both streams during the meeting.

**_Ref_**: [https://www.microsoft.com/en-us/microsoft-365/roadmap?id=80239](https://www.microsoft.com/en-us/microsoft-365/roadmap?id=80239)

### Early-Jan 2027 - Meeting Memory File Generation in Microsoft Teams

Microsoft Teams is introducing AI-generated meeting memory files, previously known as archive files, to capture key insights from meetings. These files will help Microsoft 365 Copilot and Facilitator provide more accurate, context-aware responses without storing raw meeting content, supporting stronger privacy controls. By improving how AI grounds its responses in meeting knowledge, this capability aims to make enterprise AI more reliable while keeping organizational data secure and manageable.

The files will be stored securely in tenant-owned SharePoint, enabled by default, and managed through admin controls and configurable retention settings. The targeted release is expected to begin in early-Jan 2027.

**_Ref:_** [https://admin.cloud.microsoft/#/MessageCenter/:/messages/MC1429018](https://admin.cloud.microsoft/?utm_source=chatgpt.com#/MessageCenter/:/messages/MC1429018)

### Early-Jan 2027 – Pay-As-You-Go Billing for Extra SharePoint Storage

Currently, organizations must purchase the Office 365 Extra File Storage add-on for additional SharePoint storage, which is billed in per-GB increments. It may result in paying for unused capacity. With this update, Microsoft is introducing pay-as-you-go billing based on actual storage consumption. This allows organizations to pay only for what they use, improving overall cost efficiency. General availability is expected by early January 2027.

**_Ref_**: [https://admin.cloud.microsoft/?#/MessageCenter/:/messages/MC1330893](https://admin.cloud.microsoft/?utm_source=chatgpt.com#/MessageCenter/:/messages/MC1330893)

### Jan 2027 – Granular Conditional Access Policies for Teams Meetings

Microsoft is introducing support for applying Conditional Access policies to selected sensitive Teams meetings. This will help ensure that only legitimate users and participants who meet the organization's security requirements can join these meetings. General availability is expected by early January 2027.

**_Ref_**: [https://admin.cloud.microsoft/#/MessageCenter/:/messages/MC1532256](https://admin.cloud.microsoft/?utm_source=chatgpt.com#/MessageCenter/:/messages/MC1532256)

### Jan 2027 – External Bot Detection Report in Admin Center

Microsoft is introducing new reports that allow admins to track external bot detections and monitor their access to meetings and events hosted within their tenant.

**_Ref_**: [https://www.microsoft.com/en-us/microsoft-365/roadmap?id=582050](https://www.microsoft.com/en-us/microsoft-365/roadmap?id=582050)

### Jan 2027 – Full-Workload Backup Policies for Microsoft 365 Backup

Admins can create full-workload backup policies to automatically protect all Exchange mailboxes, OneDrive accounts, and SharePoint sites across their tenant. These policies will also automatically include any newly added users or sites in the backup. General availability is expected by January 2027.

**_Ref:_** [https://admin.cloud.microsoft/?source=applauncher#/MessageCenter/:/messages/MC1387526](https://admin.cloud.microsoft/?source=applauncher#/MessageCenter/:/messages/MC1387526)

### Jan 2027 - Microsoft 365 Information Barriers v2 Introduces Enhanced Capabilities

Microsoft will upgrade Information Barriers (IB) from version 1 to version 2, introducing new capabilities like:

*   Larger segment scale
*   Multi-segment support
*   Flexible people discoverability

Existing IB v1 users can upgrade to IB v2 to access these enhanced features.

**_Ref:_** [https://www.microsoft.com/en-us/microsoft-365/roadmap?filters=&searchterms=115482](https://www.microsoft.com/en-us/microsoft-365/roadmap?filters=&searchterms=115482)

### Mid-Jan 2027 – Sensitivity Labels Support for Microsoft Entra Security Groups

Microsoft is extending label-based protection to Microsoft Entra security groups, which is currently available for Microsoft 365 groups and SharePoint sites. Group owners will be able to apply sensitivity labels during group creation or afterward through the Microsoft Entra admin center, Azure portal, PowerShell, or Microsoft Graph. The applied label will automatically enforce the configured membership and guest access policies. Once applied, a sensitivity label cannot currently be changed or removed.

**_Ref_**: [https://admin.cloud.microsoft/?ref=MessageCenter/:/messages/MC1508238](https://admin.cloud.microsoft/?ref=MessageCenter%2F%3A%2Fmessages%2FMC1508238&utm_source=chatgpt.com)

### Mid-Jan 2027 – Archive SharePoint Files Under Retention Policies in Microsoft Purview

Admins can configure retention policies in Data Lifecycle Management to automatically move inactive OneDrive and SharePoint files to Microsoft 365 Archive. Archived content will be excluded from Copilot indexing. This feature is disabled by default.

**_Ref_**: [https://admin.cloud.microsoft/#/MessageCenter/:/messages/MC1472601](https://admin.cloud.microsoft/?utm_source=chatgpt.com#/MessageCenter/:/messages/MC1472601)

### Nov 2026 – Share Local Word, Excel, and PowerPoint Files in New Outlook for Windows

New Outlook for Windows will make it easier to attach files stored locally on a user’s device. Users will be able to select local Word, Excel, and PowerPoint files directly when composing an email and send them as attachments. The capability will be enabled by default.

**_Ref_**: [https://admin.cloud.microsoft/#/MessageCenter/:/messages/MC1245222](https://admin.cloud.microsoft/#/MessageCenter/:/messages/MC1245222)

### Mid-Jan 2027 - Data Lifecycle Management: Retention based on “last accessed” for OneDrive and SharePoint files

Microsoft will introduce a "When items were last accessed" option in Purview retention policies. This will allow admins to configure retention policies based on file access history in OneDrive and SharePoint, enabling the removal of outdated data and enhancing Microsoft 365 Copilot responses. This update will be rolled out to preview by mid-Jan 2027.

**_Ref:_** [https://admin.microsoft.com/Adminportal/Home#/MessageCenter/:/messages/MC999442](https://admin.microsoft.com/Adminportal/Home#/MessageCenter/:/messages/MC999442)

### Late-Jan 2027 – Purview Integrates Adaptive Protection with Data Lifecycle Management

Microsoft Purview is making its Adaptive Protection integration with Data Lifecycle Management (DLM) generally available. This integration automatically retains content deleted by elevated-risk users for 120 days across SharePoint, OneDrive, and Exchange, helping protect against potential data sabotage. Admins can enable integration through the Microsoft Purview compliance portal, while Microsoft automatically creates and manages the required retention label and policy. General availability is expected by late January 2027.

**_Ref:_** [https://admin.cloud.microsoft/?ref=MessageCenter/:/messages/MC791110](https://admin.cloud.microsoft/?ref=MessageCenter%2F%3A%2Fmessages%2FMC791110&utm_source=chatgpt.com)

### Enhancements

### Late-Jan 2027 – Microsoft Extends DLP to Restrict Processing of External Emails in Copilot

Microsoft is extending Data Loss Prevention (DLP) support for Microsoft 365 Copilot and Copilot Chat by introducing a new capability to exclude emails from external or untrusted domains. These emails will not be used for summarization, responses, or grounding data in Copilot experiences.

The feature is available as an opt-in option. Once enabled, emails from trusted internal sources will continue to be used for Copilot responses, while content from external untrusted domains will be restricted.

**_Ref:_** [https://admin.cloud.microsoft/?#/MessageCenter/:/messages/MC1301714](https://admin.cloud.microsoft/?#/MessageCenter/:/messages/MC1301714)

### Existing Functionality Changes

### Mid-Jan 2027 – Updated Recording and Transcript Access Setting Behavior for Town Halls and Webinars

Microsoft is updating the visibility of the “Who has access to the recording or transcript” option when scheduling Teams events, including town halls and webinars, through the Events app. Going forward, this option will appear only when the corresponding RecordingForTownhall or RecordingForWebinar setting is enabled in CsTeamsEventsPolicy, instead of relying on the AllowCloudRecording setting.

**_Ref:_** [https://admin.cloud.microsoft/#/MessageCenter/:/messages/MC1550542](https://admin.cloud.microsoft/?utm_source=chatgpt.com#/MessageCenter/:/messages/MC1550542)

### Action Required

### Jan 31, 2027 – Retirement of MDE and XDR Advanced Hunting APIs

To unify the interface across Microsoft Defender products, Microsoft will retire the Microsoft Defender for Endpoint (MDE) Advanced Hunting API and Microsoft Defender XDR Advanced Hunting API.

**Solution:** Move to Microsoft Graph Security API for broader data coverage, improved consistency, and better scalability for automation and security workflows.

**_Ref:_** [https://admin.cloud.microsoft/?#/MessageCenter/:/messages/MC1220762](https://admin.cloud.microsoft/?#/MessageCenter/:/messages/MC1220762)

### Jan 31,2027 – Full Retirement of Restricted SharePoint Search

Microsoft will fully retire Restricted SharePoint Search (RSS), which limits how SharePoint content appears in Microsoft Search and Microsoft 365 Copilot, by January 31, 2027. Existing Restricted SharePoint Search configurations will not be automatically migrated to Restricted Content Discovery (RCD).

**Solution:** Organizations should migrate from Restricted SharePoint Search to Restricted Content Discovery (RCD) or adopt another appropriate control for managing content discoverability before the retirement date.

**_Ref:_** [https://admin.cloud.microsoft/?#/MessageCenter/:/messages/MC1395311](https://admin.cloud.microsoft/?#/MessageCenter/:/messages/MC1395311)

## Feb 2027 (Attention Needed: 7 )

### Early-Feb 2027 – Microsoft Entra ID Is Retiring SMS and Voice Authentication for SSPR

Microsoft Entra ID is retiring its native SMS and voice authentication methods for Self-Service Password Reset (SSPR) in 2027. Organizations will have a 50-day transition period after the rollout reaches their tenant to move affected users to alternative recovery methods, such as Microsoft Authenticator or email OTP. Admins should identify users relying on SMS or voice authentication, review SSPR policies, and configure alternative methods to avoid password reset disruptions.

**_Ref_**: [https://admin.cloud.microsoft/?ref=MessageCenter/:/messages/MC1536049](https://admin.cloud.microsoft/?ref=MessageCenter/:/messages/MC1536049)

### Early-Feb 2027 - Facilitator Proactively Detects and Resolves Knowledge Gaps in Teams Meetings

Microsoft Teams is introducing an AI-powered Facilitator capability that detects unanswered questions and knowledge gaps during meetings. It uses web search to find relevant information and shares answers directly in the meeting chat, helping participants stay focused without interrupting discussions. The feature requires a Microsoft 365 Copilot (Premium) license and must be manually enabled.

**_Ref_**: [https://admin.cloud.microsoft/?#/MessageCenter/:/messages/MC1409304](https://admin.cloud.microsoft/?#/MessageCenter/:/messages/MC1409304)

### Feb 2027 – Expiration Policies for SharePoint and OneDrive Sharing Links

Admins can configure expiration dates for ‘Anyone’ and ‘People in your organization’ links for files and folders in OneDrive and SharePoint. Admins can configure policies to control expiration requirements and limit how long sharing links remain active. Once access expires, the primary link will remain, while permissions granted directly to individuals will be preserved.

**_Ref_**: [https://www.microsoft.com/en-us/microsoft-365/roadmap?id=571399](https://www.microsoft.com/en-us/microsoft-365/roadmap?id=571399)

### Feb 2027 – Classic Publishing Site Restrictions in SharePoint Online

Microsoft is tightening restrictions on classic publishing and custom scripting in SharePoint Online starting March 1, 2027. All tenants will be blocked from creating classic publishing sites or activating publishing features. Tenants created after this date will face additional restrictions on creating or editing classic pages and adding custom scripts. Admins should update provisioning workflows, assess existing classic pages, and plan migration to modern SharePoint experiences. The rollout is expected to complete by October 2028.

**_Ref_**: [https://admin.cloud.microsoft/?ref=MessageCenter/:/messages/MC1565964](https://admin.cloud.microsoft/?ref=MessageCenter%2F%3A%2Fmessages%2FMC1565964&utm_source=chatgpt.com)

### Feb 2027 - Retirement of Copilot Studio Experiences from the Microsoft Teams App

Microsoft is continuing its transition of Copilot Studio experiences from the Microsoft Teams app to the Copilot Studio web app. As part of this change, Microsoft will discontinue the Copilot Studio app in Teams. Users will need to use the Copilot Studio web app to create, edit, and publish chatbot agents.

**_Ref_**: [https://admin.cloud.microsoft/?ref=MessageCenter/:/messages/MC1511056](https://admin.cloud.microsoft/?ref=MessageCenter/:/messages/MC1511056)

### Feb 1, 2027 – Retirement of Built-in SMS and Voice MFA in Microsoft Entra

Microsoft is retiring its built-in SMS and voice authentication service in Microsoft Entra on February 1, 2027. Organizations that continue using SMS or voice MFA must configure a supported telecom provider, as Microsoft will no longer provide these services.

Passkeys become the recommended authentication method, starting September 1, 2026. Tenants that continue relying only on Microsoft’s built-in SMS or voice authentication may experience sign-in disruptions after February 1, 2027.

**_Ref:_** [https://admin.cloud.microsoft/?#/MessageCenter/:/messages/MC1426371](https://admin.cloud.microsoft/?#/MessageCenter/:/messages/MC1426371)

### Late-Feb 2027 - Microsoft Purview Endpoint DLP will Protect Sensitive Files in Excluded Windows Folders

Microsoft Purview Endpoint DLP will extend protection to sensitive files stored in previously excluded Windows folders, such as AppData and temporary directories, starting late February 2027.

With this update, Endpoint DLP policies will apply to key file egress activities, including copying, printing, uploading, and saving files to network shares. Actions will be logged in audit mode and restricted in block mode, with block policies taking precedence when both apply.

**Action Required:**

*   Deploy Microsoft Defender anti-malware client version 4.18.26051 or later.
*   Review excluded folder paths and update DLP policies accordingly.
*   Pilot the changes in audit mode before enabling block mode.
*   Educate users and support teams about potential restrictions on file activities.

**_Ref_**: [https://admin.cloud.microsoft/?ref=MessageCenter/:/messages/MC1384420](https://admin.cloud.microsoft/?ref=MessageCenter/:/messages/MC1384420)

## Mar 2027 (Attention Needed: 9 )

### Mar 01, 2027 – Automatic Migration to New Outlook for Windows

Microsoft 365 Enterprise users will automatically switch to the new Outlook for Windows, gaining access to modern features like Copilot, theming, and time-saving options such as pinning and snoozing emails. A toggle will be available for users to revert to the classic Outlook. Admins can prevent this automatic migration via cloud policy.

The opt-out phase originally scheduled for April 2026 has been postponed to March 1, 2027, providing organizations with additional time to prepare.

**_Ref_**_:_ [https://admin.microsoft.com/#/MessageCenter/:/messages/MC949965](https://admin.microsoft.com/#/MessageCenter/:/messages/MC949965)

### Mar 2027 – Retirement of Security Questions in Microsoft Entra Self-Service Password Reset

Microsoft will retire security questions as an authentication method for Self-Service Password Reset (SSPR) in Microsoft Entra ID starting March 2027, due to security vulnerabilities and low verification reliability.

After this retirement, users will no longer be able to verify their identity using security questions during password reset. Organizations that continue relying on this method may experience failed password reset attempts, user lockouts, and increased help desk support requests.

**Solution:** Ensure users are registered with [supported authentication methods](https://learn.microsoft.com/en-us/entra/identity/authentication/tutorial-enable-sspr#select-authentication-methods-and-registration-options) before March 2027 to avoid Self-Service Password Reset failures.

**_Ref:_** [https://learn.microsoft.com/en-us/entra/identity/authentication/concept-authentication-security-questions](https://learn.microsoft.com/en-us/entra/identity/authentication/concept-authentication-security-questions)

### Mar 2027 - Classic SharePoint Publishing Site and Page Creation Will Be Disabled

Microsoft is phasing out classic SharePoint publishing capabilities as part of the transition to modern SharePoint experiences.

Starting March 1, 2027, existing tenants will no longer be able to create classic publishing sites or activate publishing features. New tenants will also have restrictions on creating classic pages and making changes that depend on custom scripts.

From October 1, 2028, existing classic user-created pages will become read-only, and custom scripting restrictions will apply across all tenants.

**_Ref:_** [https://admin.cloud.microsoft/#/MessageCenter/:/messages/MC1464926](https://admin.cloud.microsoft/#/MessageCenter/:/messages/MC1464926)

### Mid-March 2027 – Automatically Add Tag Members to Channels with Teams Workflows

Microsoft is introducing a new template, “Join member to channel when user is added to tag,” in Teams Workflows. This will allow admins to automatically add users to the respective channels when they are added to a team tag. This feature will support standard channels and shared channels that are accessible to all team members.

**_Ref_**: [https://admin.cloud.microsoft/?#/MessageCenter/:/messages/MC1540351](https://admin.cloud.microsoft/?utm_source=chatgpt.com#/MessageCenter/:/messages/MC1540351)

### Mid-Mar 2027 – Retirement of Classic DSPM and DSPM for AI Experiences

Microsoft is consolidating its Microsoft Purview Data Security Posture Management capabilities into a unified DSPM experience. As part of this change, the classic DSPM and DSPM for AI experiences will be retired.

The unified experience will provide a central place for organizations to discover, protect, and investigate data security risks across traditional data sources as well as AI applications and agents.

**_Ref:_** [https://admin.cloud.microsoft/#/MessageCenter/:/messages/MC1481315](https://admin.cloud.microsoft/#/MessageCenter/:/messages/MC1481315)

### Mid-Mar 2027 – Microsoft Purview Extends DLP and Auto-Labeling to Non-Microsoft Connected Apps

Microsoft Purview plans to expand DLP and Information Protection Auto-labeling to supported non-Microsoft connected apps, including Google Workspace, Box, Dropbox, and Salesforce. These capabilities rely on Microsoft Defender for Cloud Apps connectors to integrate supported non-Microsoft applications with Microsoft Purview.

**_Ref:_** [https://admin.cloud.microsoft/#/MessageCenter/:/messages/MC1449180](https://admin.cloud.microsoft/#/MessageCenter/:/messages/MC1449180)

### Mar 26, 2027 - Upgrade to ExchangeOnlineManagement PowerShell Module Version 3.10.1 or Later

Microsoft is rolling out security improvements to the authentication process in ExchangeOnlineManagement PowerShell module version 3.10.1 to enhance protection against potential threats. Organizations using older module versions may encounter sign-in issues with certain interactive authentication methods after the rollout begins.

**Solution**: To avoid disruptions, admins should upgrade to version 3.10.1 or later. Those already on a supported version can continue using it without any immediate changes.

**_Ref_**: [https://admin.cloud.microsoft/?ref=MessageCenter/:/messages/MC1483974](https://admin.cloud.microsoft/?ref=MessageCenter/:/messages/MC1483974)

### March 31, 2027 – Retirement of Microsoft Sentinel in the Azure Portal

Microsoft Sentinel is now generally available in the Microsoft Defender portal. As part of this transition, Microsoft plans to retire the Sentinel experience in the Azure portal after March 31, 2027. Organizations should plan their migration to the Defender portal in advance and take full advantage of the unified security operations experience offered by Microsoft Defender.

**_Ref:_** [https://learn.microsoft.com/en-us/azure/sentinel/overview?tabs=defender-portal#microsoft-sentinel-in-the-azure-portal-retirement-timeline](https://learn.microsoft.com/en-us/azure/sentinel/overview?tabs=defender-portal#microsoft-sentinel-in-the-azure-portal-retirement-timeline)

### Mar 31, 2027 – Microsoft Sentinel Retirement in Azure Portal

Microsoft is migrating Microsoft Sentinel from the Azure portal to the Microsoft Defender portal. After March 31, 2027, Microsoft Sentinel will no longer be supported in the Azure portal, and must be accessed through the Microsoft Defender portal.

The Microsoft Defender portal will become the primary management experience for Microsoft Sentinel and can be used even without Microsoft Defender XDR or a Microsoft 365 E5 license.

**_Ref:_** [https://learn.microsoft.com/en-us/azure/sentinel/overview?tabs=defender-portal#microsoft-sentinel-in-the-azure-portal-retirement-timeline](https://learn.microsoft.com/en-us/azure/sentinel/overview?tabs=defender-portal#microsoft-sentinel-in-the-azure-portal-retirement-timeline)

### Q2 2027 (Attention Needed: 10)

### April 2027 – Microsoft Purview: Bulk Deletion of Inactive OneDrive Accounts and Mailboxes for Departed Employees

Microsoft Purview is introducing a Data Lifecycle Management capability that allows admins to bulk-delete inactive OneDrive accounts and mailboxes belonging to departed employees. This will help organizations manage leftover user data, simplify offboarding, and maintain regulatory compliance without manual intervention.

**_Ref_**_:_ [https://www.microsoft.com/en-us/microsoft-365/roadmap?id=569721](https://www.microsoft.com/en-us/microsoft-365/roadmap?id=569721)

### Apr 2027 – Excel Power Query Retires the Microsoft Exchange Connector

Microsoft is retiring the existing Microsoft Exchange connector in Excel Power Query in April 2027. It will be replaced by new Exchange Mail and Exchange Calendar connectors. Existing workbooks will not automatically migrate, so workbook owners using the current connector will need to reconnect their Exchange data using the new connectors. The new connectors require Microsoft 365 Apps or Office 2024.

**_Ref:_** [https://admin.cloud.microsoft/?source=applauncher&ref=MessageCenter/:/messages/MC1461158](https://admin.cloud.microsoft/?source=applauncher&ref=MessageCenter/:/messages/MC1461158)

### Apr 1, 2027 – Exchange Online EWS Fully Retired

Exchange Web Services (EWS) in Exchange Online will be fully and permanently retired on April 1, 2027. Microsoft will progressively disable EWS beginning October 1, 2026, with the final shutdown removing the ability to use EWS in Exchange Online. Organizations should identify remaining EWS dependencies and migrate supported integrations to Microsoft Graph.

**_Ref:_** [https://admin.cloud.microsoft/?source=applauncher&ref=MessageCenter/:/messages/MC1447678](https://admin.cloud.microsoft/?source=applauncher&ref=MessageCenter/:/messages/MC1447678)

### Apr 1, 2027 - New tenant controls for retirement of non-standard file API tokens

Microsoft is removing support for pre-authenticated (tempauth) URLs in SharePoint Online and OneDrive from April 1, 2027. Applications that rely on these URLs or HTTP 302 redirects must switch to Microsoft Entra ID authentication to continue accessing files without disruption. New tenant controls will help admins test the updated behavior before the change takes effect.

Action Required

*   Identify applications using affected Microsoft Graph file APIs.
*   Update authentication methods to use Microsoft Entra ID tokens.
*   Test application compatibility using the new tenant controls.
*   Remove dependencies on embedded authentication URLs and HTTP 302 redirects.

**_Ref:_** [https://admin.cloud.microsoft/?ref=MessageCenter/:/messages/MC1492958](https://admin.cloud.microsoft/?ref=MessageCenter/:/messages/MC1492958)

### April 7, 2027 – Upgrade to Microsoft Entra Connect Sync and Application-Based Authentication

Microsoft is retiring legacy authentication for Microsoft Entra Connect Sync. Organizations must move to version 2.6.84.0 or later and switch to application-based authentication by April 7, 2027. Failure to complete these changes will interrupt directory synchronization services after the deadline.

**Action Required:** Upgrade Microsoft Entra Connect Sync and configure application-based authentication before April 7, 2027 to avoid synchronization interruptions.

**_Ref_**: [https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/reference-connect-version-history](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/reference-connect-version-history)

### May 2027 – Microsoft Entra Conditional Access Custom Controls Fully Retire

Microsoft Entra ID will fully retire Custom Controls in Conditional Access by May 2027, replacing them with External MFA for third-party MFA integrations. Custom Controls will stop being evaluated by the Conditional Access engine after the final retirement. Microsoft has already planned an earlier September 2026 milestone when administrators will no longer be able to create or modify Custom Controls.

**_Ref:_** [https://admin.cloud.microsoft/?source=applauncher&ref=MessageCenter/:/messages/MC1422061](https://admin.cloud.microsoft/?source=applauncher&ref=MessageCenter/:/messages/MC1422061)

### Late-May 2027 - Policy Alerts Improvements in Microsoft Purview Communication Compliance

Microsoft Purview Communication Compliance will let admins customize how often policy alerts are triggered and who receives email notifications. It also adds privacy features such as hidden usernames, role-based access, and audit logs. This update will be generally available from late-May 2026.

**_Ref_**: [https://admin.microsoft.com/Adminportal/Home#/MessageCenter/:/messages/MC920304](https://admin.microsoft.com/Adminportal/Home#/MessageCenter/:/messages/MC920304)

### June 2027 – DLP to Restrict Processing of External Emails in Microsoft 365 Copilot and Copilot Chat

Microsoft Purview is introducing a new DLP control that prevents Microsoft 365 Copilot and Copilot Chat from using emails from external or untrusted domains as reference data. When enabled, Copilot will continue using trusted internal Microsoft 365 data sources without affecting email delivery or user access. This setting will be disabled by default, with General Availability expected in June 2027.

**_Ref_**: [https://admin.cloud.microsoft/?#/MessageCenter/:/messages/MC1301714](https://admin.cloud.microsoft/?utm_source=chatgpt.com#/MessageCenter/:/messages/MC1301714)

### June 2027 – OneDrive Raises the macOS Sync Limit to 1 Million Items

OneDrive will increase its supported sync limit on macOS from 300,000 to 1 million items. This makes it easier to work with large SharePoint libraries and shared content on Mac devices.

The preview is available through the Insiders ring and requires devices to meet Microsoft’s hardware and configuration requirements. Devices that do not meet the requirements will continue to use the existing 300,000-item limit.

**_Ref:_** [https://www.microsoft.com/en-us/microsoft-365/roadmap?id=570448](https://www.microsoft.com/en-us/microsoft-365/roadmap?id=570448)

### June 30, 2027 – Retirement of Microsoft To Do Apps

Microsoft is retiring the Microsoft To Do apps across web, Windows, Mac, iOS, and Android on June 30, 2027. For work and school accounts, the updated My Tasks experience in Microsoft Planner will serve as the alternative. Existing To Do tasks and lists will not migrate automatically but will remain accessible through Planner until June 30, 2027. Personal account users will need to move to another task management app, as Planner is unavailable for personal accounts.

**_Ref_**: [https://support.microsoft.com/en-au/planner/to-do-to-planner](https://support.microsoft.com/en-au/planner/to-do-to-planner)

### Q3 2027 (Attention Needed: 1)

### July 1, 2027 – Retirement of SharePoint Online Remote Event Receivers

Microsoft is retiring Remote Event Receivers (RERs) in SharePoint Online as part of its platform modernization. Azure ACS-registered RERs stopped working on April 2, 2026, while Microsoft Entra ID-registered RERs will continue to function until July 1, 2027, after which all RERs will stop working.

**Solutions:** Organizations should migrate to SharePoint webhooks or Microsoft Graph change notifications before the retirement date, as no extensions will be provided.

**_Ref:_** [https://admin.cloud.microsoft/?ref=MessageCenter/:/messages/MC1411726](https://admin.cloud.microsoft/?ref=MessageCenter/:/messages/MC1411726)

### Q4 2027 (Attention Needed: 3)

### Oct 2027 – Removal of Passcode Option from Create Meeting API

In October 2027, Microsoft will remove the option to create meetings without passcodes. This means all online meetings created through the Microsoft Graph API will automatically require a passcode, and the _isPasscodeRequired_ property on the _joinMeetingIdSettings_ resource will be removed. This change ensures that every meeting is consistently secured with a passcode, simplifying meeting creation, and improving security.

**_Ref:_** [https://admin.cloud.microsoft/#/MessageCenter/:/messages/MC985483](https://admin.cloud.microsoft/#/MessageCenter/:/messages/MC985483)

### Oct 14, 2027 – Retirement of Duplicative Properties in Passkey (FIDO2) Authentication Methods Policy

To align with the updated passkey policy API schema that supports group-based passkey profiles, Microsoft will retire _isAttestationEnforced_ and _keyRestrictions_ from the fido2AuthenticationMethodConfiguration API. During the transition, these properties will sync with attestationEnforcement and keyRestrictions in the Default passkey profile.

**Solution:** Admins should update configurations, automations, and integrations to use the new schema.

**_Ref_**: [https://admin.cloud.microsoft/?#/MessageCenter/:/messages/MC1188230](https://admin.cloud.microsoft/?#/MessageCenter/:/messages/MC1188230)

### Oct 15, 2027 - Retirement of Search-UnifiedAuditLog Cmdlet

Microsoft is retiring the Search-UnifiedAuditLog PowerShell cmdlet on October 15, 2027. Organizations should migrate their existing audit log search scripts and workflows to the Microsoft Graph AuditLogQuery API. It offers improved scalability, reliability, and more granular workload-level permissions.

**_Ref_**: [https://admin.cloud.microsoft/?ref=MessageCenter/:/messages/MC1505599](https://admin.cloud.microsoft/?ref=MessageCenter/:/messages/MC1505599)

In conclusion, navigating the ever-evolving landscape of Microsoft 365 requires staying informed about the changes 🔍. By proactively adapting to these changes, you can optimize your Microsoft 365 experience, maximize productivity, and effectively plan for the future. 💪

_Don’t miss out on the latest buzz in Microsoft 365! 🐝_

### _We’re committed to keeping this blog fresh with the most current information. Stay tuned for the latest updates!_  

[https://blog.admindroid.com/microsoft-365-end-of-support-milestones/](https://blog.admindroid.com/microsoft-365-end-of-support-milestones/)