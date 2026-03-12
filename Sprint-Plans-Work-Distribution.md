# Sprint Plan

## Project
**Event Lottery System Application**

This page summarizes the work completed across Sprint 1 and Sprint 2, based on the team task distribution and the completed user stories shown in the backlog screenshot.

---

## Sprint 1 Plan and Deliverables

### Sprint 1 Goal
Set up the project foundation by organizing the backlog, defining system responsibilities, and preparing the initial user experience design.

### Team Assignments
- **Hasrat & George**
  - Posted all user stories to the backlog project
  - Organized the initial project backlog structure

- **Dimitry & Kenneth**
  - Completed the CRC cards
  - Helped define class responsibilities and collaborations for the main system components

- **Edwin & Fawaz**
  - Created the UI mockups
  - Completed the storyboard sequences for major user flows

### Sprint 1 Outcome
By the end of Sprint 1, the team had:
- A complete backlog with user stories posted
- CRC cards for the main components of the application
- UI mockups and storyboard sequences to guide implementation in later sprints

---

## Sprint 2 Plan and Completed User Stories

### Sprint 2 Goal
Implement the first major set of entrant, organizer, and administrator features for the Event Lottery System.

### Team Member Mapping
- **KennethJ1** = **Kenneth Joseph**
- **esdavid1307** = **Edwin David**
- **hasratsi-del** = **Hasratsi**
- **DimaLimanets / limanets** = **Dimitry Limanets**
- **fmansoor-03** = **Fawaz Mansoor**

---

## Sprint 2 Completed Work by Team Member

### Kenneth Joseph
- **US 02.01.01** – As an organizer, I want to create a new event and generate a unique promotional QR code that links to the event description and event poster in the app.
- **US 01.02.01** – As an entrant, I want to provide my personal information such as name, email and optional phone number in the app.
- **US 01.07.01** – As an entrant, I want to be identified by my device, so that I don't have to use a username and password.

### Edwin David
- **US 02.06.01** – As an organizer, I want to view a list of all chosen entrants who are invited to apply.
- **US 01.05.04** – As an entrant, I want to know how many total entrants are on the waiting list for an event.
- **US 01.06.02** – As an entrant, I want to be able to sign up for an event from the event details.

### Hasratsi
- **US 03.01.01** – As an administrator, I want to be able to remove events.
- **US 03.02.01** – As an administrator, I want to be able to remove profiles.
- **US 03.03.01** – As an administrator, I want to be able to remove images.
- **US 03.04.01** – As an administrator, I want to be able to browse events.
- **US 03.05.01** – As an administrator, I want to be able to browse profiles.
- **US 03.06.01** – As an administrator, I want to be able to browse images that are uploaded so I can remove them if necessary.
- **US 03.07.01** – As an administrator, I want to remove organizers that violate app policy.
- **US 03.08.01** – As an administrator, I want to review logs of all notifications sent to entrants by organizers.
- **US 01.02.02** – As an entrant, I want to update information such as name, email and contact information on my profile.
- **US 01.02.03** – As an entrant, I want to have a history of events I have registered for, whether I was selected or not.

### Dimitry Limanets
- **US 02.05.02** – As an organizer, I want to set the system to sample a specified number of attendees to register for the event.
- **US 02.05.03** – As an organizer, I want to be able to draw a replacement applicant from the pooling system when a previously selected applicant cancels or rejects the invitation.
- **US 01.02.04** – As an entrant, I want to delete my profile if I no longer wish to use the app.
- **US 01.05.01** – As an entrant, I want another chance to be chosen from the waiting list if a selected user declines an invitation to sign up.

### Fawaz Mansoor
- **US 01.01.03** – As an entrant, I want to be able to see a list of events that I can join the waiting list for.
- **US 01.01.04** – As an entrant, I want to filter events based on my interests and availability.
- **US 01.04.01** – As an entrant, I want to receive notification when I am chosen to participate from the waiting list.
- **US 01.04.02** – As an entrant, I want to receive notification of when I am not chosen on the app.
- **US 01.04.03** – As an entrant, I want to opt out of receiving notifications from organizers and admins.
- **US 01.05.02** – As an entrant, I want to be able to accept the invitation to register/sign up when chosen to participate in an event.
- **US 01.05.03** – As an entrant, I want to be able to decline an invitation when chosen to participate in an event.
- **US 01.05.05** – As an entrant, I want to be informed about the criteria or guidelines for the lottery selection process.
- **US 01.06.01** – As an entrant, I want to view event details within the app by scanning the promotional QR code.
- **US 02.04.02** – As an organizer, I want to update an event poster to provide visual information to entrants.

---

## Proposed Sprint 2 Completion Order and Dates

> Note: The dates below are a **proposed implementation order** based on feature dependencies and what would make sense to complete first during Sprint 2.

| Proposed Completion Date | User Story | Assignee | Reason for Order |
|---|---|---|---|
| 2025-10-06 | **US 02.01.01** | Kenneth Joseph | Event creation and QR generation is a core organizer feature that enables many later entrant features |
| 2025-10-07 | **US 01.01.03** | Fawaz Mansoor | Users need to see available events before interacting with them |
| 2025-10-08 | **US 01.01.04** | Fawaz Mansoor | Filtering is a logical extension of event browsing |
| 2025-10-09 | **US 01.02.01** | Kenneth Joseph | Entrant profile creation is needed early for personalization and registration |
| 2025-10-10 | **US 01.02.02** | Hasratsi | Profile update should follow initial profile setup |
| 2025-10-11 | **US 01.02.03** | Hasratsi | Event history depends on the existence of user participation records |
| 2025-10-12 | **US 01.02.04** | Dimitry Limanets | Profile deletion comes after basic profile management is in place |
| 2025-10-13 | **US 01.07.01** | Kenneth Joseph | Device-based identification supports simplified login and profile continuity |
| 2025-10-14 | **US 02.05.02** | Dimitry Limanets | Organizer lottery sampling is a key system feature once events and entrants exist |
| 2025-10-15 | **US 02.06.01** | Edwin David | Viewing chosen entrants depends on sampling being completed |
| 2025-10-16 | **US 01.04.01** | Fawaz Mansoor | Winner notification follows the selection of entrants |
| 2025-10-17 | **US 01.04.02** | Fawaz Mansoor | Non-selected notifications follow the same lottery flow |
| 2025-10-18 | **US 01.04.03** | Fawaz Mansoor | Notification preferences should come after notification flow exists |
| 2025-10-19 | **US 01.05.01** | Dimitry Limanets | Replacement logic depends on the initial selection process |
| 2025-10-20 | **US 01.05.02** | Fawaz Mansoor | Accepting invitations happens after entrants are notified |
| 2025-10-21 | **US 01.05.03** | Fawaz Mansoor | Declining invitations is the companion feature to acceptance |
| 2025-10-22 | **US 01.05.04** | Edwin David | Waitlist count becomes meaningful once entrant registration exists |
| 2025-10-23 | **US 01.05.05** | Fawaz Mansoor | Lottery criteria display supports transparency once lottery flow is implemented |
| 2025-10-24 | **US 02.05.03** | Dimitry Limanets | Replacement drawing logically follows decline/cancellation handling |
| 2025-10-25 | **US 01.06.01** | Fawaz Mansoor | QR-based event detail viewing depends on QR generation being available |
| 2025-10-26 | **US 01.06.02** | Edwin David | Signing up from event details depends on event details view being functional |
| 2025-10-27 | **US 02.04.02** | Fawaz Mansoor | Poster update is an organizer enhancement that can be done after event creation |
| 2025-10-28 | **US 03.04.01** | Hasratsi | Admin browsing of events should come before event moderation/removal |
| 2025-10-29 | **US 03.05.01** | Hasratsi | Admin browsing of profiles should come before profile removal |
| 2025-10-30 | **US 03.06.01** | Hasratsi | Admin browsing of uploaded images should come before image moderation |
| 2025-10-31 | **US 03.01.01** | Hasratsi | Event removal depends on event administration tools being available |
| 2025-11-01 | **US 03.02.01** | Hasratsi | Profile removal depends on profile administration tools being available |
| 2025-11-02 | **US 03.03.01** | Hasratsi | Image removal depends on image administration tools being available |
| 2025-11-03 | **US 03.07.01** | Hasratsi | Organizer removal is a higher-level admin control once browsing/moderation exists |
| 2025-11-04 | **US 03.08.01** | Hasratsi | Notification log review fits after notification-related features have been implemented |

---

## Sprint 2 Summary

Sprint 2 focused on implementing the first major set of core features for all three system roles:

- **Entrant features** such as event browsing, filtering, QR-based event viewing, profile management, notifications, and invitation handling
- **Organizer features** such as event creation, QR generation, lottery sampling, replacement selection, poster updates, and viewing selected entrants
- **Administrator features** such as browsing and removing events, profiles, images, organizers, and reviewing notification logs

This sprint established the core system workflow for:
1. Creating events
2. Allowing entrants to discover and interact with events
3. Running lottery selection
4. Managing notification and invitation flows
5. Supporting administrative oversight

---