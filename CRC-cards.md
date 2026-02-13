# Template for CRC cards

***

# <Subsystem Name>

### <ClassName>

| Responsibilities | Collaborators |
|---|---|
| <Responsibility 1 (one sentence)> | <Collaborator 1> |
| <Responsibility 2 (one sentence)> | <Collaborator 2> |
| <Responsibility 3 (one sentence)> | <Collaborator 3> |
| <Responsibility 4 (one sentence)> | <Collaborator 4> |
| <Responsibility 5 (one sentence)> | <Collaborator 5> |

# CRC Cards

This page lists our CRC cards (Class–Responsibility–Collaborator) for the Event Lottery System application.

---

# CRC Cards — Pathos Event Lottery

These CRC cards cover the full project problem description (entrant, organizer, admin), including lottery/pooling, QR scanning, Firebase, image upload, notifications, and optional geolocation.

---

# Domain Models

### Event

| Responsibilities | Collaborators |
|---|---|
| Create an event (organizer) | OrganizerEventController |
| Store event identity (eventId) and basic info (name, description, time/place, price) | EventRepository |
| Store registration window (open/close dates) | EventRepository |
| Store event capacity | EventRepository |
| Store organizerId reference | Organizer extending UserProfile |
| Store geolocation (geolocation required on/off) | GeoService, Entrant extending UserProfile, WaitingListRepository |
| Provide event registration status (registration is open/closed) | EventController |
| Store poster event reference | EventService | 

### UserProfile

| Responsibilities | Collaborators |
|---|---|
| Store entrant info (name, email, optional phone) | ProfileRepository |
| Store role (entrant/organizer/admin) | RoleService |
| Store notification preference (opt-in/opt-out) | NotificationService |
| Store deviceId association | DeviceIdentityService |

### WaitingListEntry

| Responsibilities | Collaborators |
|---|---|
| Represent an entrant’s membership in an event waiting list | WaitingListRepository |
| Store join time | WaitingListRepository |
| Store join location | GeoService, Event |
| Store status (waiting/invited/accepted/declined/cancelled) | LotteryService |

### NotificationRecord

| Responsibilities | Collaborators |
|---|---|
| Record a notification sent (type, eventId, recipientId, time) | NotificationLogRepository |
| Support admin review of notifications | AdminController |

---

# (Firebase / Storage)

### EventRepository

| Responsibilities | Collaborators |
|---|---|
| Fetch/browse events (entrant/admin) | EventController |
| Update event fields (dates, capacity, settings) | OrganizerEventController |
| Delete events (admin) | AdminController |

### ProfileRepository

| Responsibilities | Collaborators |
|---|---|
| Create/update profiles | ProfileController |
| Fetch profiles (admin browse) | AdminController |
| Delete profiles (entrant or admin) | AdminController |

### WaitingListRepository

| Responsibilities | Collaborators |
|---|---|
| Add entrant to waiting list | WaitingListController |
| Remove entrant from waiting list | WaitingListController |
| Query waiting list count for an event | WaitingListController |
| Query entrants by status (waiting/invited/accepted/declined/cancelled) | LotteryService |
| Persist status transitions (invited -> accepted/declined OR waiting/cancelled) | LotteryService |

### ImageStorageRepository

| Responsibilities | Collaborators |
|---|---|
| Upload event poster images | PosterService |
| Replace/update poster images | PosterService |
| Delete poster images (admin) | AdminController |

### NotificationLogRepository

| Responsibilities | Collaborators |
|---|---|
| Store notification records | NotificationService |
| Query notification logs for admin review | AdminController |

---

# Core Services (Feature Logic)

### DeviceIdentityService

| Responsibilities | Collaborators |
|---|---|
| Provide stable device-based identity (no username/password) | ProfileRepository |
| Link deviceId to profile | ProfileController |
| Help prevent duplicate waiting list joins per event | WaitingListController |
| Store device geolocation if setting is turned on  | Geolocation | 

### RoleService

This one we will look over, device based determination of Role seems difficult 

| Responsibilities | Collaborators |
|---|---|
| Determine current user’s role (entrant/organizer/admin) | ProfileRepository |
| Gate access to organizer/admin actions | NavigationController |

### QRCodeService

| Responsibilities | Collaborators |
|---|---|
| Generate promotional QR code for an event | EventRepository |
| Decode scanned QR code into eventId | Event |
| Validate scanned code corresponds to an existing event | EventRepository |

### GeoService 

| Responsibilities | Collaborators |
|---|---|
| Capture join location when entrant joins waiting list  | WaitingListController |
| Enforce geolocation requirement for events that also require it | WaitingListController |
| Provide join-location data for organizer map view | OrganizerWaitingListController |

### LotteryService

| Responsibilities | Collaborators |
|---|---|
| Randomly select N entrants from waiting list for an Event (pooling/draw) | WaitingListRepository |
| Mark selected entrants as invited | WaitingListRepository |
| Send out notification that entrant was invited | NotificationService |
| Handle accept invitation (invited -> accepted) | WaitingListRepository |
| Handle decline invitation (invited → declined) | WaitingListRepository |
| Draw replacement when someone declines/cancels | WaitingListRepository |
| Provide invited/accepted/cancelled/final lists | OrganizerLotteryController |
| Provide “selection criteria/guidelines” text for entrants | EventDetailsActivity |

### NotificationService

| Responsibilities | Collaborators |
|---|---|
| Notify entrants when they are invited | NotificationLogRepository |
| Notify entrants when they are  not selected | NotificationLogRepository |
| Send organizer broadcasts (all waiting / selected / cancelled) | NotificationLogRepository |
| Trigger notifications when lottery state changes | LotteryService |

### ExportService

This one might need to be edited 

| Responsibilities | Collaborators |
|---|---|
| Export final enrolled/accepted list as CSV | LotteryService |
| Pull contact info for export (if included) | ProfileRepository |

### PosterService

| Responsibilities | Collaborators |
|---|---|
| Upload poster image for an event | ImageStorageRepository |
| Update/replace poster image | ImageStorageRepository |
| Provide poster reference to event details | EventRepository |

---

# Controllers

### EventController

| Responsibilities | Collaborators |
|---|---|
| Browse events list (entrant/admin) | EventRepository |
| Provide event details to UI | EventRepository |
| Determine if registration is open/closed | Event |
| Apply basic filtering (interests/availability) | EventFilterService |


### WaitingListController

| Responsibilities | Collaborators |
|---|---|
| Join waiting list for event | WaitingListRepository |
| Leave waiting list for event | WaitingListRepository |
| Prevent duplicate joins for same event | DeviceIdentityService |
| Store join metadata (time + geo(if enforced) | GeoService |
| Provide waiting list count to UI | WaitingListRepository |

### ProfileController

| Responsibilities | Collaborators |
|---|---|
| Create profile (name/email/phone optional) | ProfileRepository |
| Update profile info | ProfileRepository |
| Delete profile (entrant request) | ProfileRepository |
| Toggle notification opt-out | NotificationService |

### OrganizerEventController

| Responsibilities | Collaborators |
|---|---|
| Create/publish a new event | EventRepository |
| Set registration period | EventRepository |
| Set capacity | EventRepository |
| Enable/disable geolocation requirement | EventRepository |
| Generate promotional QR code after publish | QRCodeService |
| Attach/update poster reference | PosterService |

### OrganizerWaitingListController

| Responsibilities | Collaborators |
|---|---|
| View entrants on waiting list | WaitingListRepository |
| View waiting list count and basic stats | WaitingListRepository |
| View join-location map (optional) | GeoService |

### OrganizerLotteryController

| Responsibilities | Collaborators |
|---|---|
| Set draw size (sample N attendees) | LotteryService |
| Trigger draw when registration closes | LotteryService |
| View invited list | WaitingListRepository |
| View cancelled list | WaitingListRepository |
| View final accepted/enrolled list | WaitingListRepository |
| Cancel entrants that did not sign up (if supported) | LotteryService |
| Export final list as CSV | ExportService |
| Notify chosen entrants | NotificationService |
| Broadcast messages (waiting/selected/cancelled) | NotificationService |

### AdminController

| Responsibilities | Collaborators |
|---|---|
| Remove events | EventRepository |
| Remove profiles | ProfileRepository |
| Remove images | ImageStorageRepository |
| Browse events | EventRepository |
| Browse profiles | ProfileRepository |
| Browse images | ImageStorageRepository |
| Remove organizers that violate policy | ProfileRepository |
| Review logs of notifications sent | NotificationLogRepository |

---

# UI (Screens)







