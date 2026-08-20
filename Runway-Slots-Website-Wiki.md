<html><head></head><body><h1>Runway Slots Website Wiki</h1><p>Welcome to the <strong>Runway Slots Website Wiki</strong>.</p><p>This wiki explains how to use the main functions of the Runway Slots Website, how the different tools interact with the shared database, and the known limitations users should be aware of.</p><blockquote><p><strong>Important:</strong> The Runway Slots Website is an operational assistance and formatting tool. It does not confirm airport slots and does not replace official airport, coordinator, airline, or regulatory systems.</p></blockquote><hr><h2>Contents</h2><ul><li><p><a href="https://chatgpt.com/g/g-p-67e3da8a01b481919f7271a5cb6bc572-runway-slots-website/c/6a86e635-63a0-83eb-ad7e-9e2b441c88a4#1-overview">1. Overview</a></p></li><li><p><a href="https://chatgpt.com/g/g-p-67e3da8a01b481919f7271a5cb6bc572-runway-slots-website/c/6a86e635-63a0-83eb-ad7e-9e2b441c88a4#2-getting-started">2. Getting Started</a></p></li><li><p><a href="https://chatgpt.com/g/g-p-67e3da8a01b481919f7271a5cb6bc572-runway-slots-website/c/6a86e635-63a0-83eb-ad7e-9e2b441c88a4#3-website-navigation">3. Website Navigation</a></p></li><li><p><a href="https://chatgpt.com/g/g-p-67e3da8a01b481919f7271a5cb6bc572-runway-slots-website/c/6a86e635-63a0-83eb-ad7e-9e2b441c88a4#4-multi-flight-scr-generator">4. Multi Flight SCR Generator</a></p></li><li><p><a href="https://chatgpt.com/g/g-p-67e3da8a01b481919f7271a5cb6bc572-runway-slots-website/c/6a86e635-63a0-83eb-ad7e-9e2b441c88a4#5-scr-request-types">5. SCR Request Types</a></p></li><li><p><a href="https://chatgpt.com/g/g-p-67e3da8a01b481919f7271a5cb6bc572-runway-slots-website/c/6a86e635-63a0-83eb-ad7e-9e2b441c88a4#6-gcr-format-generator">6. GCR Format Generator</a></p></li><li><p><a href="https://chatgpt.com/g/g-p-67e3da8a01b481919f7271a5cb6bc572-runway-slots-website/c/6a86e635-63a0-83eb-ad7e-9e2b441c88a4#7-airport-database">7. Airport Database</a></p></li><li><p><a href="https://chatgpt.com/g/g-p-67e3da8a01b481919f7271a5cb6bc572-runway-slots-website/c/6a86e635-63a0-83eb-ad7e-9e2b441c88a4#8-aircraft-type-database">8. Aircraft Type Database</a></p></li><li><p><a href="https://chatgpt.com/g/g-p-67e3da8a01b481919f7271a5cb6bc572-runway-slots-website/c/6a86e635-63a0-83eb-ad7e-9e2b441c88a4#9-scr-and-gcr-history">9. SCR and GCR History</a></p></li><li><p><a href="https://chatgpt.com/g/g-p-67e3da8a01b481919f7271a5cb6bc572-runway-slots-website/c/6a86e635-63a0-83eb-ad7e-9e2b441c88a4#10-slot-activity-counter">10. Slot Activity Counter</a></p></li><li><p><a href="https://chatgpt.com/g/g-p-67e3da8a01b481919f7271a5cb6bc572-runway-slots-website/c/6a86e635-63a0-83eb-ad7e-9e2b441c88a4#11-connected-users">11. Connected Users</a></p></li><li><p><a href="https://chatgpt.com/g/g-p-67e3da8a01b481919f7271a5cb6bc572-runway-slots-website/c/6a86e635-63a0-83eb-ad7e-9e2b441c88a4#12-analytics">12. Analytics</a></p></li><li><p><a href="https://chatgpt.com/g/g-p-67e3da8a01b481919f7271a5cb6bc572-runway-slots-website/c/6a86e635-63a0-83eb-ad7e-9e2b441c88a4#13-firebase-status">13. Firebase Status</a></p></li><li><p><a href="https://chatgpt.com/g/g-p-67e3da8a01b481919f7271a5cb6bc572-runway-slots-website/c/6a86e635-63a0-83eb-ad7e-9e2b441c88a4#14-email-functions">14. Email Functions</a></p></li><li><p><a href="https://chatgpt.com/g/g-p-67e3da8a01b481919f7271a5cb6bc572-runway-slots-website/c/6a86e635-63a0-83eb-ad7e-9e2b441c88a4#15-auto-refresh-and-browser-storage">15. Auto Refresh and Browser Storage</a></p></li><li><p><a href="https://chatgpt.com/g/g-p-67e3da8a01b481919f7271a5cb6bc572-runway-slots-website/c/6a86e635-63a0-83eb-ad7e-9e2b441c88a4#16-recommended-workflow">16. Recommended Workflow</a></p></li><li><p><a href="https://chatgpt.com/g/g-p-67e3da8a01b481919f7271a5cb6bc572-runway-slots-website/c/6a86e635-63a0-83eb-ad7e-9e2b441c88a4#17-system-limitations">17. System Limitations</a></p></li><li><p><a href="https://chatgpt.com/g/g-p-67e3da8a01b481919f7271a5cb6bc572-runway-slots-website/c/6a86e635-63a0-83eb-ad7e-9e2b441c88a4#18-troubleshooting">18. Troubleshooting</a></p></li><li><p><a href="https://chatgpt.com/g/g-p-67e3da8a01b481919f7271a5cb6bc572-runway-slots-website/c/6a86e635-63a0-83eb-ad7e-9e2b441c88a4#19-experimental-features">19. Experimental Features</a></p></li><li><p><a href="https://chatgpt.com/g/g-p-67e3da8a01b481919f7271a5cb6bc572-runway-slots-website/c/6a86e635-63a0-83eb-ad7e-9e2b441c88a4#20-data-and-security-guidance">20. Data and Security Guidance</a></p></li></ul><hr><h1>1. Overview</h1><p>The <strong>Runway Slots Website</strong> is designed to simplify common slot desk and operational tasks.</p><p>The website can be used to:</p><ul><li><p>Generate SCR messages.</p></li><li><p>Generate GCR messages.</p></li><li><p>Process multiple flights.</p></li><li><p>Search airport information.</p></li><li><p>Maintain an aircraft type database.</p></li><li><p>Store shared SCR and GCR history.</p></li><li><p>Display slot activity statistics.</p></li><li><p>View realtime analytics.</p></li><li><p>Display connected users.</p></li><li><p>Provide operational tools and quick links.</p></li></ul><p>Most shared information is stored using <strong>Firebase Realtime Database</strong>.</p><p>This means changes made by one user may become visible to other users without requiring a manual refresh.</p><hr><h1>2. Getting Started</h1><h2>2.1 Welcome Page</h2><p>When opening the website, users may be asked to enter their name.</p><p>The name is used for website personalisation and may also be attached to certain activity records.</p><p>The website may display a greeting such as:</p><ul><li><p>Good Morning</p></li><li><p>Good Afternoon</p></li><li><p>Good Evening</p></li></ul><p>depending on the current time.</p><hr><h2>2.2 Session Expiry</h2><p>The website may require the user to enter their name again after the configured session period.</p><p>Currently, the intended session period is approximately <strong>four days</strong>.</p><p>Session expiry only affects local website access/personalisation.</p><p>It does <strong>not</strong> automatically delete:</p><ul><li><p>SCR History</p></li><li><p>GCR History</p></li><li><p>Airport records</p></li><li><p>Aircraft records</p></li><li><p>Analytics data</p></li></ul><p>stored in Firebase.</p><hr><h1>3. Website Navigation</h1><p>The navigation bar may contain the following pages:</p>
Page | Purpose
-- | --
Home | Main landing page
SIR Request | SIR-related functionality
Multi Flight | Generate SCR requests
Airport Database | Search and maintain airport information
Aircraft Type Database | Search and maintain aircraft types
GCR Format | Generate GCR requests
Turnaround Format | Turnaround-related tools
Quick Links | Frequently used external resources
Analytics | View website and slot activity
SCR Backup | Backup SCR generation functionality
Experimental | Features still under development
System Updates | Website update information
Log Issues | Report problems or incorrect behaviour

<p>When Firebase is unavailable, affected functionality may include:</p><ul><li><p>Airport Database</p></li><li><p>Aircraft Type Database</p></li><li><p>SCR History</p></li><li><p>GCR History</p></li><li><p>Counters</p></li><li><p>Connected Users</p></li><li><p>Analytics</p></li><li><p>Saving new records</p></li></ul><p>Some local generator functions may continue to operate.</p><hr><h1>14. Email Functions</h1><p>Some generator pages provide <strong>Send Email</strong> or similar controls.</p><p>The website may automatically prepare:</p><ul><li><p>Recipient</p></li><li><p>Subject</p></li><li><p>SCR/GCR content</p></li></ul><p>based on information stored in the Airport Database.</p><hr><h2>14.1 General Aviation Email</h2><p>When the relevant service type is General Aviation, the website may prefer the airport's <strong>General Aviation Email</strong>.</p><p>If no GA email exists, it may fall back to the standard airport email.</p><hr><h2>14.2 Email Limitation</h2><p>Preparing an email does not mean the email was successfully delivered.</p><p>The user should confirm:</p><ul><li><p>Recipient</p></li><li><p>Subject</p></li><li><p>Message content</p></li></ul><p>before sending.</p><p>The website cannot guarantee:</p><ul><li><p>Mail delivery.</p></li><li><p>Receipt.</p></li><li><p>Reading.</p></li><li><p>Coordinator response.</p></li><li><p>Slot approval.</p></li></ul><hr><h1>15. Auto Refresh and Browser Storage</h1><h2>15.1 Auto Refresh</h2><p>Some pages support automatic refresh.</p><p>Where enabled, the page may refresh periodically to retrieve newer information.</p><p>Avoid leaving unsaved text in a page that may refresh automatically.</p><hr><h2>15.2 Local Storage</h2><p>The website may use browser <code inline="">localStorage</code> for:</p><ul><li><p>Username</p></li><li><p>Session information</p></li><li><p>Auto-refresh preference</p></li><li><p>Other interface preferences</p></li></ul><p>Clearing browser data may remove these settings.</p><p>Using another browser or device may also require preferences to be entered again.</p><hr><h1>16. Recommended Workflow</h1><p>For every operational request:</p><ol><li><p>Enter the flight information.</p></li><li><p>Select NEW, CHANGE or CANCEL.</p></li><li><p>Select the correct service type.</p></li><li><p>Generate the SCR/GCR.</p></li><li><p>Review the flight number.</p></li><li><p>Review the airport.</p></li><li><p>Review the date.</p></li><li><p>Review departure and arrival times.</p></li><li><p>Review aircraft type.</p></li><li><p>Review aircraft registration.</p></li><li><p>Review service type.</p></li><li><p>Review seat configuration where applicable.</p></li><li><p>Confirm the email recipient.</p></li><li><p>Copy or prepare the email.</p></li><li><p>Perform a final manual check.</p></li><li><p>Send the request.</p></li><li><p>Await coordinator response.</p></li><li><p>Treat only the coordinator's response as confirmation.</p></li></ol><hr><h1>17. System Limitations</h1><h2>17.1 No Slot Confirmation</h2><p>The website does not confirm airport slots.</p><p>Only the relevant coordinator or authorised system can confirm whether a slot has been:</p><ul><li><p>Allocated</p></li><li><p>Changed</p></li><li><p>Cancelled</p></li><li><p>Rejected</p></li></ul><hr><h2>17.2 Not an Official Coordinator System</h2><p>The Runway Slots Website does not replace:</p><ul><li><p>Airport slot coordinator systems</p></li><li><p>Airport operating systems</p></li><li><p>Airline operational systems</p></li><li><p>EUROCONTROL systems</p></li><li><p>Regulatory systems</p></li><li><p>Handling systems</p></li></ul><hr><h2>17.3 User Verification Required</h2><p>All generated messages must be checked manually.</p><p>Particular attention should be given to:</p><ul><li><p>Airport</p></li><li><p>Date</p></li><li><p>Time</p></li><li><p>Flight</p></li><li><p>Aircraft</p></li><li><p>Service type</p></li><li><p>Seats</p></li><li><p>Registration</p></li><li><p>Message type</p></li><li><p>Email recipient</p></li></ul><hr><h2>17.4 Input Formatting</h2><p>The generator relies on input being entered in the expected format.</p><p>For example:</p><p><code inline="">FR9531P BLQ OPO 19AUG2026 1040 1320 EIDLX 738</code></p><p>Missing fields, additional fields or unusual formatting may cause incorrect parsing.</p><hr><h2>17.5 Database Accuracy</h2><p>Information stored in the Airport and Aircraft databases may be:</p><ul><li><p>Incorrect</p></li><li><p>Outdated</p></li><li><p>Incomplete</p></li><li><p>Entered incorrectly by another user</p></li></ul><p>Important information should be verified against an authoritative source where necessary.</p><hr><h2>17.6 Shared Database</h2><p>Firebase records are shared.</p><p>Changes made by one user may affect other users.</p><p>Care should therefore be taken when:</p><ul><li><p>Editing airports</p></li><li><p>Adding aircraft</p></li><li><p>Deleting history</p></li><li><p>Modifying existing information</p></li></ul><hr><h2>17.7 Simultaneous Editing</h2><p>Two users may update the same information at nearly the same time.</p><p>Depending on the database operation, the most recently saved change may become the visible version.</p><hr><h2>17.8 Internet Dependency</h2><p>Most shared functionality requires an internet connection.</p><p>Without an internet connection, the website may be unable to:</p><ul><li><p>Search airports</p></li><li><p>Search aircraft</p></li><li><p>Save history</p></li><li><p>Update counters</p></li><li><p>Load analytics</p></li><li><p>Display connected users</p></li></ul><hr><h2>17.9 History Is Not an Audit Record</h2><p>SCR History and GCR History should not automatically be used as an official compliance or audit record.</p><p>They primarily show website-generated activity.</p><hr><h2>17.10 Automatic Calculations</h2><p>Automated calculations may include:</p><ul><li><p>IATA season</p></li><li><p>Day-of-operation</p></li><li><p>Aircraft code conversions</p></li><li><p>Seat configuration</p></li><li><p>Flight number normalisation</p></li></ul><p>Unusual operations may require manual verification.</p><hr><h2>17.11 Connected Users Are Approximate</h2><p>The connected user counter measures active connections rather than confirmed individual users.</p><hr><h2>17.12 Analytics Are Database Dependent</h2><p>If records are missing or removed, analytics may no longer match historical operational activity.</p><hr><h2>17.13 Browser Compatibility</h2><p>Website behaviour may vary between browsers.</p><p>The recommended approach is to use a modern browser with:</p><ul><li><p>JavaScript enabled</p></li><li><p>Local storage enabled</p></li><li><p>Internet access</p></li><li><p>Current security updates</p></li></ul><hr><h1>18. Troubleshooting</h1><h2>Airport Not Found</h2><p><strong>Cause:</strong> Airport does not exist in Firebase.</p><p><strong>Solution:</strong> Add it through the Airport Database or verify the entered airport code.</p><hr><h2>Aircraft Not Found</h2><p><strong>Cause:</strong> Aircraft code does not exist in the Aircraft Type Database.</p><p><strong>Solution:</strong> Add the aircraft and confirm the SCR code and seating configuration.</p><hr><h2>History Not Loading</h2><p>Check:</p><ol><li><p>Internet connection.</p></li><li><p>Firebase status.</p></li><li><p>Browser console for errors.</p></li><li><p>Firebase database permissions.</p></li><li><p>Whether the correct database path is being used.</p></li></ol><hr><h2>Counters Not Updating</h2><p>Possible causes include:</p><ul><li><p>Failed Firebase write.</p></li><li><p>Database rules preventing the update.</p></li><li><p>Incorrect database path.</p></li><li><p>Counter code not being triggered.</p></li><li><p>Network interruption.</p></li></ul><hr><h2>Analytics Taking a Long Time</h2><p>Analytics may take longer when large volumes of historical information must be downloaded.</p><p>Wait for the loading indicator to complete before assuming the page has failed.</p><hr><h2>Generated Output Looks Incorrect</h2><p>Do not send it.</p><p>Check:</p><ol><li><p>Input order.</p></li><li><p>Date.</p></li><li><p>Airport code.</p></li><li><p>Aircraft type.</p></li><li><p>Service type.</p></li><li><p>Request type.</p></li><li><p>Database aircraft information.</p></li></ol><p>If the output remains incorrect, report the issue.</p><hr><h1>19. Experimental Features</h1><p>Features marked <strong>EXPERIMENTAL</strong> are under active development.</p><p>They may:</p><ul><li><p>Change.</p></li><li><p>Be incomplete.</p></li><li><p>Produce unexpected results.</p></li><li><p>Be temporarily unavailable.</p></li><li><p>Be removed.</p></li></ul><p>Do not rely solely on experimental functionality for operationally critical decisions.</p><hr><h1>20. Data and Security Guidance</h1><p>Do not store unnecessary confidential information within shared website databases.</p><p>Do not enter:</p><ul><li><p>Passwords</p></li><li><p>API keys</p></li><li><p>Authentication tokens</p></li><li><p>Personal documents</p></li><li><p>Sensitive personal information</p></li><li><p>Security credentials</p></li></ul><p>Only operational information necessary for the intended website function should be stored.</p><hr><h1>Final Reminder</h1><blockquote><p><strong>Always check the generated SCR or GCR before sending it.</strong></p></blockquote><p>The Runway Slots Website is intended to make repetitive formatting and information retrieval faster and more consistent.</p><p>It remains the user's responsibility to ensure that every request is correct.</p><p>If information displayed by the website conflicts with an airport, coordinator, aviation authority or another authoritative source, the <strong>authoritative source takes precedence</strong>.</p></body></html># Runway Slots Website Wiki

Welcome to the **Runway Slots Website Wiki**.

This wiki explains how to use the main functions of the Runway Slots Website, how the different tools interact with the shared Firebase database, and the known limitations users should be aware of.

> **Important:** The Runway Slots Website is an operational assistance and formatting tool. It does not confirm airport slots and does not replace official airport, coordinator, airline, or regulatory systems.

---

## Contents

* [[1. Overview](https://chatgpt.com/g/g-p-67e3da8a01b481919f7271a5cb6bc572-runway-slots-website/c/6a86e635-63a0-83eb-ad7e-9e2b441c88a4#1-overview)](#1-overview)
* [[2. Getting Started](https://chatgpt.com/g/g-p-67e3da8a01b481919f7271a5cb6bc572-runway-slots-website/c/6a86e635-63a0-83eb-ad7e-9e2b441c88a4#2-getting-started)](#2-getting-started)
* [[3. Website Navigation](https://chatgpt.com/g/g-p-67e3da8a01b481919f7271a5cb6bc572-runway-slots-website/c/6a86e635-63a0-83eb-ad7e-9e2b441c88a4#3-website-navigation)](#3-website-navigation)
* [[4. Multi Flight SCR Generator](https://chatgpt.com/g/g-p-67e3da8a01b481919f7271a5cb6bc572-runway-slots-website/c/6a86e635-63a0-83eb-ad7e-9e2b441c88a4#4-multi-flight-scr-generator)](#4-multi-flight-scr-generator)
* [[5. SCR Request Types](https://chatgpt.com/g/g-p-67e3da8a01b481919f7271a5cb6bc572-runway-slots-website/c/6a86e635-63a0-83eb-ad7e-9e2b441c88a4#5-scr-request-types)](#5-scr-request-types)
* [[6. GCR Format Generator](https://chatgpt.com/g/g-p-67e3da8a01b481919f7271a5cb6bc572-runway-slots-website/c/6a86e635-63a0-83eb-ad7e-9e2b441c88a4#6-gcr-format-generator)](#6-gcr-format-generator)
* [[7. Airport Database](https://chatgpt.com/g/g-p-67e3da8a01b481919f7271a5cb6bc572-runway-slots-website/c/6a86e635-63a0-83eb-ad7e-9e2b441c88a4#7-airport-database)](#7-airport-database)
* [[8. Aircraft Type Database](https://chatgpt.com/g/g-p-67e3da8a01b481919f7271a5cb6bc572-runway-slots-website/c/6a86e635-63a0-83eb-ad7e-9e2b441c88a4#8-aircraft-type-database)](#8-aircraft-type-database)
* [[9. SCR and GCR History](https://chatgpt.com/g/g-p-67e3da8a01b481919f7271a5cb6bc572-runway-slots-website/c/6a86e635-63a0-83eb-ad7e-9e2b441c88a4#9-scr-and-gcr-history)](#9-scr-and-gcr-history)
* [[10. Slot Activity Counter](https://chatgpt.com/g/g-p-67e3da8a01b481919f7271a5cb6bc572-runway-slots-website/c/6a86e635-63a0-83eb-ad7e-9e2b441c88a4#10-slot-activity-counter)](#10-slot-activity-counter)
* [[11. Connected Users](https://chatgpt.com/g/g-p-67e3da8a01b481919f7271a5cb6bc572-runway-slots-website/c/6a86e635-63a0-83eb-ad7e-9e2b441c88a4#11-connected-users)](#11-connected-users)
* [[12. Analytics](https://chatgpt.com/g/g-p-67e3da8a01b481919f7271a5cb6bc572-runway-slots-website/c/6a86e635-63a0-83eb-ad7e-9e2b441c88a4#12-analytics)](#12-analytics)
* [[13. Firebase Status](https://chatgpt.com/g/g-p-67e3da8a01b481919f7271a5cb6bc572-runway-slots-website/c/6a86e635-63a0-83eb-ad7e-9e2b441c88a4#13-firebase-status)](#13-firebase-status)
* [[14. Email Functions](https://chatgpt.com/g/g-p-67e3da8a01b481919f7271a5cb6bc572-runway-slots-website/c/6a86e635-63a0-83eb-ad7e-9e2b441c88a4#14-email-functions)](#14-email-functions)
* [[15. Auto Refresh and Browser Storage](https://chatgpt.com/g/g-p-67e3da8a01b481919f7271a5cb6bc572-runway-slots-website/c/6a86e635-63a0-83eb-ad7e-9e2b441c88a4#15-auto-refresh-and-browser-storage)](#15-auto-refresh-and-browser-storage)
* [[16. Recommended Workflow](https://chatgpt.com/g/g-p-67e3da8a01b481919f7271a5cb6bc572-runway-slots-website/c/6a86e635-63a0-83eb-ad7e-9e2b441c88a4#16-recommended-workflow)](#16-recommended-workflow)
* [[17. System Limitations](https://chatgpt.com/g/g-p-67e3da8a01b481919f7271a5cb6bc572-runway-slots-website/c/6a86e635-63a0-83eb-ad7e-9e2b441c88a4#17-system-limitations)](#17-system-limitations)
* [[18. Troubleshooting](https://chatgpt.com/g/g-p-67e3da8a01b481919f7271a5cb6bc572-runway-slots-website/c/6a86e635-63a0-83eb-ad7e-9e2b441c88a4#18-troubleshooting)](#18-troubleshooting)
* [[19. Experimental Features](https://chatgpt.com/g/g-p-67e3da8a01b481919f7271a5cb6bc572-runway-slots-website/c/6a86e635-63a0-83eb-ad7e-9e2b441c88a4#19-experimental-features)](#19-experimental-features)
* [[20. Data and Security Guidance](https://chatgpt.com/g/g-p-67e3da8a01b481919f7271a5cb6bc572-runway-slots-website/c/6a86e635-63a0-83eb-ad7e-9e2b441c88a4#20-data-and-security-guidance)](#20-data-and-security-guidance)

---

# 1. Overview

The **Runway Slots Website** is designed to simplify common slot desk and operational tasks.

The website can be used to:

* Generate SCR messages.
* Generate GCR messages.
* Process multiple flights.
* Search airport information.
* Maintain an aircraft type database.
* Store shared SCR and GCR history.
* Display slot activity statistics.
* View realtime analytics.
* Display connected users.
* Provide operational tools and quick links.

Most shared information is stored using **Firebase Realtime Database**.

This means changes made by one user may become visible to other users without requiring a manual refresh.

---

# 2. Getting Started

## 2.1 Welcome Page

When opening the website, users may be asked to enter their name.

The name is used for website personalisation and may also be attached to certain activity records.

The website may display a greeting such as:

* Good Morning
* Good Afternoon
* Good Evening

depending on the current time.

---

## 2.2 Session Expiry

The website may require the user to enter their name again after the configured session period.

Currently, the intended session period is approximately **four days**.

Session expiry only affects local website access/personalisation.

It does **not** automatically delete:

* SCR History
* GCR History
* Airport records
* Aircraft records
* Analytics data

stored in Firebase.

---

# 3. Website Navigation

The navigation bar may contain the following pages:

| Page                       | Purpose                                 |
| -------------------------- | --------------------------------------- |
| **Home**                   | Main landing page                       |
| **SIR Request**            | SIR-related functionality               |
| **Multi Flight**           | Generate SCR requests                   |
| **Airport Database**       | Search and maintain airport information |
| **Aircraft Type Database** | Search and maintain aircraft types      |
| **GCR Format**             | Generate GCR requests                   |
| **Turnaround Format**      | Turnaround-related tools                |
| **Quick Links**            | Frequently used external resources      |
| **Analytics**              | View website and slot activity          |
| **SCR Backup**             | Backup SCR generation functionality     |
| **Experimental**           | Features still under development        |
| **System Updates**         | Website update information              |
| **Log Issues**             | Report problems or incorrect behaviour  |

Available pages may change as the website is developed.

---

# 4. Multi Flight SCR Generator

The **Multi Flight SCR Generator** is the main tool used for creating SCR messages.

It supports:

* NEW
* CHANGE
* CANCEL

requests.

Multiple flight movements can be entered at the same time.

---

## 4.1 Input Format

Enter one flight per line.

Example:

`FR9531P BLQ OPO 19AUG2026 1040 1320 EIDLX 738`

The expected information is normally:

| Position | Information    | Example   |
| -------- | -------------- | --------- |
| 1        | Flight number  | FR9531P   |
| 2        | Origin         | BLQ       |
| 3        | Destination    | OPO       |
| 4        | Date           | 19AUG2026 |
| 5        | Departure time | 1040      |
| 6        | Arrival time   | 1320      |
| 7        | Registration   | EIDLX     |
| 8        | Aircraft type  | 738       |

Each additional flight should be entered on a separate line.

---

## 4.2 Automatic Processing

The website may automatically determine or generate:

* Airport
* Flight number formatting
* Aircraft registration
* Aircraft type
* SCR aircraft code
* Seat configuration
* Day-of-operation code
* IATA season
* Arrival and departure lines
* Service type
* Coordinator email address
* SCR SI line

The output should always be reviewed before it is sent.

---

# 5. SCR Request Types

## 5.1 NEW SCR

Use **NEW SLOT** when requesting a new slot.

### Procedure

1. Open **Multi Flight**.
2. Select **NEW SLOT**.
3. Select the correct service type.
4. Enter the flight information.
5. Select **Generate**.
6. Review the generated SCR.
7. Confirm the airport and times.
8. Confirm the aircraft information.
9. Copy or prepare the email.
10. Perform a final check before sending.

---

## 5.2 CHANGE SCR

Use **CHANGE SCR** when an existing movement needs to be altered.

The website may generate:

* **C-line** — existing slot information.
* **R-line** — requested replacement information.

The R-line may be editable.

Possible editable information includes:

* Flight number
* Date
* Day
* Aircraft
* Time
* Airport
* Service type

After editing the requested slot, select the appropriate **Update** function before copying or emailing the SCR.

> **Warning:** Ensure that the C-line represents the slot currently held and that the R-line represents the requested replacement.

---

## 5.3 CANCEL SCR

Use **CANCEL SLOT** to request cancellation of an existing slot.

Before sending, confirm:

* Flight number
* Date
* Airport
* Arrival/departure time
* Aircraft information

A cancellation generated by the website is not confirmation that the slot has been cancelled by the coordinator.

---

# 6. GCR Format Generator

The **GCR Format Generator** is used for airports requiring GCR-format requests.

GCR processing normally uses the airport's **ICAO code** rather than the IATA code.

Example:

`FR2X LIME LEMG 21MAY2026 0745 0955 CL5 MABTE`

---

## 6.1 GCR Request Types

The generator supports:

* NEW GCR
* CHANGE GCR
* CANCEL GCR

---

## 6.2 NEW GCR

Select **NEW SLOT**, enter the movement and generate the request.

The website may automatically generate:

* Arrival line
* Departure line
* Aircraft seating code
* GI line
* Airport information
* Email subject
* Coordinator email

---

## 6.3 CHANGE GCR

CHANGE requests use existing and replacement movements.

The generated lines should normally remain paired:

`C → R`

for each movement.

For example:

* C arrival
* R arrival
* C departure
* R departure

> **Important:** Do not rearrange C and R lines unless the required GCR format specifically requires it.

---

## 6.4 CANCEL GCR

Select **CANCEL SLOT** and enter the movement being cancelled.

Check:

* ICAO airport
* Flight number
* Date
* Aircraft
* Arrival time
* Departure time

before sending.

---

# 7. Airport Database

The **Airport Database** provides information used by several tools on the website.

Airport records may contain:

| Field                  | Description                 |
| ---------------------- | --------------------------- |
| IATA Code              | Three-letter airport code   |
| ICAO Code              | Four-letter airport code    |
| Airport Name           | Airport name                |
| Country                | Country                     |
| Email                  | Standard slot/contact email |
| General Aviation Email | GA-specific contact         |
| Contact Number         | Airport/contact telephone   |
| Summer Level           | Summer coordination level   |
| Winter Level           | Winter coordination level   |
| GCR                    | Whether GCR may be required |
| PPR                    | Whether PPR may be required |
| Additional Information | Operational notes           |

---

## 7.1 Searching for an Airport

Enter the airport's **IATA code** into the Airport Database search field.

Example:

`DUB`

The matching airport record will be displayed if available.

---

## 7.2 Adding an Airport

If an airport is missing:

1. Open **Airport Database**.
2. Select the add/edit function.
3. Enter the IATA code.
4. Enter the ICAO code.
5. Enter the airport name.
6. Enter country information.
7. Add contact email addresses.
8. Add coordination levels.
9. Add GCR/PPR information where known.
10. Add useful operational information.
11. Save the airport.

> Only enter information obtained from a reliable source.

---

## 7.3 Airport Not Found

If an airport is not found while generating an SCR, the website may display an **Airport Not Found** prompt.

The user may be able to:

* Add the airport; or
* Skip the airport.

Skipping may mean the website cannot automatically provide:

* Email address
* Coordination level
* GCR status
* PPR status
* Operational notes

---

# 8. Aircraft Type Database

Aircraft type information is stored separately in the **Aircraft Type Database**.

A record may contain:

| Field      | Description                       |
| ---------- | --------------------------------- |
| Input Code | Aircraft code entered by the user |
| SCR Code   | Code used in generated SCR        |
| Seats      | Seat configuration                |
| Name       | Aircraft type/name                |

---

## 8.1 Automatic Aircraft Lookup

When an aircraft type is entered into the SCR generator, the website searches the Aircraft Type Database.

Example:

`738`

The database may convert this to the relevant SCR aircraft code automatically.

---

## 8.2 Aircraft Type Not Found

If the aircraft type does not exist, the website may display an aircraft creation form.

Enter:

* Aircraft input code
* SCR code
* Number of seats
* Aircraft name

and save the record.

Once saved, the aircraft becomes available to other users of the shared database.

> **Warning:** Incorrect aircraft information can affect every future request using that aircraft code.

---

# 9. SCR and GCR History

## 9.1 SCR History

Generated SCR activity may be stored under **SCR History**.

Possible information includes:

* Request type
* Flight
* Airport
* Date
* Time
* Aircraft registration
* Aircraft type
* User
* Creation date/time

---

## 9.2 GCR History

Generated GCR requests may be stored separately under **GCR History**.

The history is shared between connected users.

---

## 9.3 Important History Limitation

A history record means that the website recorded the request.

It does **not** necessarily mean that:

* The email was sent.
* The coordinator received it.
* The coordinator accepted it.
* The slot was confirmed.
* The flight operated.

History should therefore be treated as **website activity history**, not confirmation history.

---

# 10. Slot Activity Counter

The website may display counters such as:

| Counter    | Meaning                            |
| ---------- | ---------------------------------- |
| **NEW**    | Number of new requests recorded    |
| **CHANGE** | Number of change requests recorded |
| **CANCEL** | Number of cancellations recorded   |
| **TOTAL**  | Total website activity             |

These figures measure activity processed through the website.

They do not represent confirmed airport slots.

---

# 11. Connected Users

Some pages display the number of currently connected users.

This uses realtime database connectivity.

The counter can help indicate whether other users currently have the website open.

## Limitation

The figure should be treated as approximate.

For example:

* One person using two devices may appear twice.
* Multiple browser tabs may affect the count depending on implementation.
* Temporary network interruptions can affect the displayed number.

It should not be used as an official staff attendance or personnel count.

---

# 12. Analytics

The **Analytics** page displays information calculated from stored activity.

Possible analytics include:

* Total requests
* NEW requests
* CHANGE requests
* CANCEL requests
* Airport usage
* Historical activity
* Request distribution
* Trends over time

---

## 12.1 Loading

Analytics may take longer to load because the website must retrieve and process historical records from Firebase.

A loading screen or progress indicator may be shown while data is being retrieved.

---

## 12.2 Analytics Limitations

Analytics only represent data available within the website database.

They do not automatically include:

* Requests created outside the website.
* Requests sent manually.
* Requests created in external coordinator systems.
* Missing or deleted history.

Analytics should therefore not automatically be considered official company statistics.

---

# 13. Firebase Status

Pages may display a Firebase connection indicator.

Typical status:

| Status          | Meaning                                          |
| --------------- | ------------------------------------------------ |
| 🟢 Connected    | Firebase appears available                       |
| 🔴 Disconnected | Firebase connection unavailable/problem detected |

When Firebase is unavailable, affected functionality may include:

* Airport Database
* Aircraft Type Database
* SCR History
* GCR History
* Counters
* Connected Users
* Analytics
* Saving new records

Some local generator functions may continue to operate.

---

# 14. Email Functions

Some generator pages provide **Send Email** or similar controls.

The website may automatically prepare:

* Recipient
* Subject
* SCR/GCR content

based on information stored in the Airport Database.

---

## 14.1 General Aviation Email

When the relevant service type is General Aviation, the website may prefer the airport's **General Aviation Email**.

If no GA email exists, it may fall back to the standard airport email.

---

## 14.2 Email Limitation

Preparing an email does not mean the email was successfully delivered.

The user should confirm:

* Recipient
* Subject
* Message content

before sending.

The website cannot guarantee:

* Mail delivery.
* Receipt.
* Reading.
* Coordinator response.
* Slot approval.

---

# 15. Auto Refresh and Browser Storage

## 15.1 Auto Refresh

Some pages support automatic refresh.

Where enabled, the page may refresh periodically to retrieve newer information.

Avoid leaving unsaved text in a page that may refresh automatically.

---

## 15.2 Local Storage

The website may use browser `localStorage` for:

* Username
* Session information
* Auto-refresh preference
* Other interface preferences

Clearing browser data may remove these settings.

Using another browser or device may also require preferences to be entered again.

---

# 16. Recommended Workflow

For every operational request:

1. Enter the flight information.
2. Select NEW, CHANGE or CANCEL.
3. Select the correct service type.
4. Generate the SCR/GCR.
5. Review the flight number.
6. Review the airport.
7. Review the date.
8. Review departure and arrival times.
9. Review aircraft type.
10. Review aircraft registration.
11. Review service type.
12. Review seat configuration where applicable.
13. Confirm the email recipient.
14. Copy or prepare the email.
15. Perform a final manual check.
16. Send the request.
17. Await coordinator response.
18. Treat only the coordinator's response as confirmation.

---

# 17. System Limitations

## 17.1 No Slot Confirmation

The website does not confirm airport slots.

Only the relevant coordinator or authorised system can confirm whether a slot has been:

* Allocated
* Changed
* Cancelled
* Rejected

---

## 17.2 Not an Official Coordinator System

The Runway Slots Website does not replace:

* Airport slot coordinator systems
* Airport operating systems
* Airline operational systems
* EUROCONTROL systems
* Regulatory systems
* Handling systems

---

## 17.3 User Verification Required

All generated messages must be checked manually.

Particular attention should be given to:

* Airport
* Date
* Time
* Flight
* Aircraft
* Service type
* Seats
* Registration
* Message type
* Email recipient

---

## 17.4 Input Formatting

The generator relies on input being entered in the expected format.

For example:

`FR9531P BLQ OPO 19AUG2026 1040 1320 EIDLX 738`

Missing fields, additional fields or unusual formatting may cause incorrect parsing.

---

## 17.5 Database Accuracy

Information stored in the Airport and Aircraft databases may be:

* Incorrect
* Outdated
* Incomplete
* Entered incorrectly by another user

Important information should be verified against an authoritative source where necessary.

---

## 17.6 Shared Database

Firebase records are shared.

Changes made by one user may affect other users.

Care should therefore be taken when:

* Editing airports
* Adding aircraft
* Deleting history
* Modifying existing information

---

## 17.7 Simultaneous Editing

Two users may update the same information at nearly the same time.

Depending on the database operation, the most recently saved change may become the visible version.

---

## 17.8 Internet Dependency

Most shared functionality requires an internet connection.

Without an internet connection, the website may be unable to:

* Search airports
* Search aircraft
* Save history
* Update counters
* Load analytics
* Display connected users

---

## 17.9 History Is Not an Audit Record

SCR History and GCR History should not automatically be used as an official compliance or audit record.

They primarily show website-generated activity.

---

## 17.10 Automatic Calculations

Automated calculations may include:

* IATA season
* Day-of-operation
* Aircraft code conversions
* Seat configuration
* Flight number normalisation

Unusual operations may require manual verification.

---

## 17.11 Connected Users Are Approximate

The connected user counter measures active connections rather than confirmed individual users.

---

## 17.12 Analytics Are Database Dependent

If records are missing or removed, analytics may no longer match historical operational activity.

---

## 17.13 Browser Compatibility

Website behaviour may vary between browsers.

The recommended approach is to use a modern browser with:

* JavaScript enabled
* Local storage enabled
* Internet access
* Current security updates

---

# 18. Troubleshooting

## Airport Not Found

**Cause:** Airport does not exist in Firebase.

**Solution:** Add it through the Airport Database or verify the entered airport code.

---

## Aircraft Not Found

**Cause:** Aircraft code does not exist in the Aircraft Type Database.

**Solution:** Add the aircraft and confirm the SCR code and seating configuration.

---

## History Not Loading

Check:

1. Internet connection.
2. Firebase status.
3. Browser console for errors.
4. Firebase database permissions.
5. Whether the correct database path is being used.

---

## Counters Not Updating

Possible causes include:

* Failed Firebase write.
* Database rules preventing the update.
* Incorrect database path.
* Counter code not being triggered.
* Network interruption.

---

## Analytics Taking a Long Time

Analytics may take longer when large volumes of historical information must be downloaded.

Wait for the loading indicator to complete before assuming the page has failed.

---

## Generated Output Looks Incorrect

Do not send it.

Check:

1. Input order.
2. Date.
3. Airport code.
4. Aircraft type.
5. Service type.
6. Request type.
7. Database aircraft information.

If the output remains incorrect, report the issue.

---

# 19. Experimental Features

Features marked **EXPERIMENTAL** are under active development.

They may:

* Change.
* Be incomplete.
* Produce unexpected results.
* Be temporarily unavailable.
* Be removed.

Do not rely solely on experimental functionality for operationally critical decisions.

---

# 20. Data and Security Guidance

Do not store unnecessary confidential information within shared website databases.

Do not enter:

* Passwords
* API keys
* Authentication tokens
* Personal documents
* Sensitive personal information
* Security credentials

Only operational information necessary for the intended website function should be stored.

---

# Final Reminder

> **Always check the generated SCR or GCR before sending it.**

The Runway Slots Website is intended to make repetitive formatting and information retrieval faster and more consistent.

It remains the user's responsibility to ensure that every request is correct.

If information displayed by the website conflicts with an airport, coordinator, aviation authority or another authoritative source, the **authoritative source takes precedence**.