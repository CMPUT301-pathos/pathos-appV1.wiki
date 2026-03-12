# Sprint Plan

## Project
**Event Lottery System**



---

## Sprint 1

### Sprint Goal
The goal of Sprint 1 was to get the project organized and build the foundation needed before implementation started. This included setting up the backlog, working through the system design, and preparing early interface ideas for the app.

### Work Completed

**Hasrat & George**
- Added all user stories to the backlog project
- Organized the backlog so the team could track progress clearly

**Dimitry & Kenneth**
- Completed the CRC cards
- Helped define the main responsibilities and interactions between classes

**Edwin & Fawaz**
- Created the UI mockups
- Completed storyboard sequences for the main user flows

### Sprint 1 Summary
By the end of Sprint 1, the team had the backlog set up, CRC cards completed, and the first round of UI planning done. This gave the team a clear direction going into implementation.

---

## Sprint 2

### Sprint Goal
The goal of Sprint 2 was to implement the first major set of user stories across the entrant, organizer, and administrator roles.

### Sprint 2 Timeline
- **March 7 to March 11:** Main implementation period
- **March 11 to March 13:** UI improvements, cleanup, and refinement of completed features

During the March 11 to March 13 period, each team member revisited the user stories they had worked on, improved the UI, and made refinements where needed.

During this same period, **George** focused on:
- creating and updating UML diagrams
- reviewing the documentation for the codebase
- checking that each completed user story had a corresponding test case

### Team Member Names
- **KennethJ1** = Kenneth Joseph
- **esdavid1307** = Edwin David
- **hasratsi-del** = Hasratsi
- **DimaLimanets / limanets** = Dimitry Limanets
- **fmansoor-03** = Fawaz Mansoor

---

## Sprint 2 Work by Team Member

### Kenneth Joseph
- **Sprint Plan** - Drafted sprint plan, organized work distribution, project work flow. Ruleset for change configuration management, (user implementations were to be worked on via a seperate non-target branch, then implemented into main via a pull request).
- **UI skeleton** - Created a default UI template for other group members to continue from. 
- **US 02.01.01** – Create a new event and generate a unique promotional QR code
- **US 01.02.01** – Provide personal information such as name, email, and optional phone number
- **US 01.07.01** – Be identified by device so no username and password is required
- **US 01.02.02** – Update personal and contact information on profile(implemented test case) 


### Edwin David
- **US 02.06.01** – View the list of chosen entrants who are invited to apply
- **US 01.05.04** – See how many total entrants are on the waiting list for an event
- **US 01.06.02** – Sign up for an event from the event details page

### Hasratsi
- **US 03.01.01** – Remove events
- **US 03.02.01** – Remove profiles
- **US 03.03.01** – Remove images
- **US 03.04.01** – Browse events
- **US 03.05.01** – Browse profiles
- **US 03.06.01** – Browse uploaded images
- **US 03.07.01** – Remove organizers that violate app policy
- **US 03.08.01** – Review logs of notifications sent to entrants by organizers
- **US 01.02.02** – Update personal and contact information on profile

### Dimitry Limanets
- **US 02.05.02** – Set the system to sample a specified number of attendees
- **US 02.05.03** – Draw a replacement applicant when a selected applicant cancels or rejects the invitation
- **US 01.02.04** – Delete profile
- **US 01.05.01** – Get another chance to be chosen if a selected user declines

### Fawaz Mansoor
- **US 01.01.03** – View a list of events available to join
- **US 01.01.04** – Filter events based on interests and availability
- **US 01.04.01** – Receive notification when chosen
- **US 01.04.02** – Receive notification when not chosen
- **US 01.04.03** – Opt out of notifications from organizers and admins
- **US 01.05.02** – Accept an invitation to register when chosen
- **US 01.05.03** – Decline an invitation when chosen
- **US 01.05.05** – View the criteria or guidelines for the lottery process
- **US 01.06.01** – View event details by scanning the promotional QR code
- **US 02.04.02** – Update an event poster

### George
- UML diagrams for sprint deliverables
- Documentation review and corrections
- Ensured completed user stories had test cases

---

## Sprint 2 Completion Order

The team started coding on **March 7** and finished the main Sprint 2 implementation by **March 11**. The order below reflects a reasonable completion sequence based on how the features depend on each other.

| Date to be implemented| User Story | Team Member |
|---|---|---|
| March 7 | **US 02.01.01** – Create a new event and generate a unique promotional QR code | Kenneth Joseph |
| March 7 | **US 01.01.03** – View a list of events that can be joined | Fawaz Mansoor |
| March 7 | **US 03.04.01** – Browse events as an administrator | Hasratsi |
| March 7 | **US 01.02.01** – Provide personal information in the app | Kenneth Joseph |
| March 8 | **US 01.01.04** – Filter events based on interests and availability | Fawaz Mansoor |
| March 8 | **US 01.02.02** – Update profile information | Hasratsi |
| March 8 | **US 01.02.04** – Delete profile | Dimitry Limanets |
| March 8 | **US 03.05.01** – Browse profiles as an administrator | Hasratsi |
| March 8 | **US 03.06.01** – Browse uploaded images as an administrator | Hasratsi |
| March 8 | **US 01.07.01** – Be identified by device | Kenneth Joseph |
| March 9 | **US 02.05.02** – Sample a specified number of attendees | Dimitry Limanets |
| March 9 | **US 02.06.01** – View list of chosen entrants | Edwin David |
| March 9 | **US 01.04.01** – Receive notification when chosen | Fawaz Mansoor |
| March 9 | **US 01.04.02** – Receive notification when not chosen | Fawaz Mansoor |
| March 9 | **US 01.05.04** – View total number of entrants on waiting list | Edwin David |
| March 9 | **US 03.01.01** – Remove events | Hasratsi |
| March 10 | **US 01.04.03** – Opt out of notifications | Fawaz Mansoor |
| March 10 | **US 01.05.01** – Get another chance if a selected user declines | Dimitry Limanets |
| March 10 | **US 01.05.02** – Accept invitation to register | Fawaz Mansoor |
| March 10 | **US 01.05.03** – Decline invitation to register | Fawaz Mansoor |
| March 10 | **US 01.02.03** – View event history | Hasratsi |
| March 10 | **US 03.02.01** – Remove profiles | Hasratsi |
| March 10 | **US 03.03.01** – Remove images | Hasratsi |
| March 11 | **US 02.05.03** – Draw replacement applicant | Dimitry Limanets |
| March 11 | **US 01.05.05** – View lottery selection criteria | Fawaz Mansoor |
| March 11 | **US 01.06.01** – View event details by scanning QR code | Fawaz Mansoor |
| March 11 | **US 01.06.02** – Sign up for an event from event details | Edwin David |
| March 11 | **US 02.04.02** – Update an event poster | Fawaz Mansoor |
| March 11 | **US 03.07.01** – Remove organizers that violate app policy | Hasratsi |
| March 11 | **US 03.08.01** – Review notification logs | Hasratsi |

---

## Sprint 2 Refinement Phase

From **March 11 to March 13**, the team focused on improving what had already been built rather than starting new functionality.

During this time:
- each person improved the UI of the user stories they worked on
- each person revisited and refined their own implemented features
- the team cleaned up and improved overall consistency across the app
- George worked on UML diagrams, documentation, and testing coverage

This part of the sprint was important because it helped make the app more polished and easier to maintain.

---


