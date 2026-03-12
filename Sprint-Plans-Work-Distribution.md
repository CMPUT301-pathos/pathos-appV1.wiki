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

### Sprint 2 Timeline
- **March 7 – March 11:** Core implementation of Sprint 2 user stories
- **March 11 – March 13:** UI improvements, refinement, and reiteration on implemented user stories
- During this refinement period, **each team member** reviewed and improved the UI and revisited the user stories they had implemented
- **George** focused on:
  - UML diagrams
  - Ensuring documentation was correct for the codebase
  - Verifying that each user story had a corresponding test case implemented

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
- **US 03.07.01** – As an administrator I want to remove organizers that violate app policy.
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

### George
- UML diagrams for the sprint deliverables
- Documentation review and corrections for the codebase
- Verification that each implemented user story had a corresponding test case

---

## Sprint 2 Completion Dates

The team began Sprint 2 coding on **March 7** and completed the main implementations by **March 11**. The completion dates below reflect a reasonable implementation order based on feature dependencies and the work shown in the backlog.

| Completion Date | User Story | Assignee |
|---|---|---|
| March 7 | **US 02.01.01** – Create a new event and generate a unique promotional QR code | Kenneth Joseph |
| March 7 | **US 01.01.03** – View a list of events available to join | Fawaz Mansoor |
| March 7 | **US 03.04.01** – Browse events as an administrator | Hasratsi |
| March 7 | **US 01.02.01** – Provide personal information in the app | Kenneth Joseph |
| March 8 | **US 01.01.04** – Filter events based on interests and availability | Fawaz Mansoor |
| March 8 | **US 01.02.02** – Update personal/contact information on profile | Hasratsi |
| March 8 | **US 01.02.04** – Delete profile | Dimitry Limanets |
| March 8 | **US 03.05.01** – Browse profiles as an administrator | Hasratsi |
| March 8 | **US 03.06.01** – Browse uploaded images as an administrator | Hasratsi |
| March 8 | **US 01.07.01** – Be identified by device without username and password | Kenneth Joseph |
| March 9 | **US 02.05.02** – Set system to sample a specified number of attendees | Dimitry Limanets |
| March 9 | **US 02.06.01** – View list of chosen entrants invited to apply | Edwin David |
| March 9 | **US 01.04.01** – Receive notification when chosen | Fawaz Mansoor |
| March 9 | **US 01.04.02** – Receive notification when not chosen | Fawaz Mansoor |
| March 9 | **US 01.05.04** – Know total entrants on waiting list for an event | Edwin David |
| March 9 | **US 03.01.01** – Remove events as an administrator | Hasratsi |
| March 10 | **US 01.04.03** – Opt out of notifications from organizers and admins | Fawaz Mansoor |
| March 10 | **US 01.05.01** – Get another chance if a selected user declines | Dimitry Limanets |
| March 10 | **US 01.05.02** – Accept invitation to register when chosen | Fawaz Mansoor |
| March 10 | **US 01.05.03** – Decline invitation when chosen | Fawaz Mansoor |
| March 10 | **US 01.02.03** – View history of registered events and outcomes | Hasratsi |
| March 10 | **US 03.02.01** – Remove profiles as an administrator | Hasratsi |
| March 10 | **US 03.03.01** – Remove images as an administrator | Hasratsi |
| March 11 | **US 02.05.03** – Draw replacement applicant when selected applicant cancels or rejects | Dimitry Limanets |
| March 11 | **US 01.05.05** – Be informed about lottery selection criteria or guidelines | Fawaz Mansoor |
| March 11 | **US 01.06.01** – View event details by scanning promotional QR code | Fawaz Mansoor |
| March 11 | **US 01.06.02** – Sign up for an event from event details | Edwin David |
| March 11 | **US 02.04.02** – Update an event poster | Fawaz Mansoor |
| March 11 | **US 03.07.01** – Remove organizers that violate app policy | Hasratsi |
| March 11 | **US 03.08.01** – Review logs of all notifications sent to entrants | Hasratsi |

---

## Sprint 2 Refinement and Reiteration Phase

### March 11 – March 13
After the main implementation period ended, the team spent additional time refining the sprint deliverables.

During this phase:
- **Each team member** improved the UI of the features they implemented
- **Each team member** revisited and refined their user stories
- The team performed reiteration and cleanup across completed functionality
- **George** completed UML-related work, reviewed documentation quality, and ensured that implemented user stories had test cases

This phase should improve consistency, polish, maintainability, and readiness for demonstration.

---

## Sprint 2 Summary

Sprint 2 focused on implementing the first major set of core features for all three system roles:

- **Entrant features** such as event browsing, filtering, profile management, notifications, invitation handling, QR event viewing, and event sign-up
- **Organizer features** such as event creation, QR generation, lottery sampling, replacement selection, poster updates, and viewing selected entrants
- **Administrator features** such as browsing and removing events, profiles, images, organizers, and reviewing notification logs

This sprint established the core workflow of the Event Lottery System:
1. Organizers create events and generate QR codes
2. Entrants browse, filter, and view events
3. Entrants manage profiles and participate in event registration flows
4. Organizers run the lottery and manage invitations
5. Administrators oversee moderation and system management
6. The team then refined UI, documentation, UML, and testing coverage during the final sprint days

---