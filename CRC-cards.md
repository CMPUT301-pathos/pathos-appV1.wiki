# CRC Cards — Pathos Event Lottery (Project Part 2)

This page documents our **initial object-oriented analysis** using CRC cards (Class–Responsibility–Collaborator), focusing on the **most important anticipated classes** from the project description: lottery/pooling, QR scanning, Firebase persistence, image upload, notifications, and optional geolocation.

---

# Domain Models

## Event

| Responsibilities | Collaborators |
|---|---|
| Hold event details and rules (name/description/time/place/price/capacity) | EventRepository |
| Track registration window and expose whether registration is open/closed | EventRepository, EventController |
| Reference organizer identity (organizerId) | ProfileRepository, PathosRoleGate |
| Reference optional poster and optional geolocation requirement | PosterService, GeoJoinPolicy |
| Provide summary/details for browsing and QR landing page | EventController, BeaconQrService |

## UserProfile

| Responsibilities | Collaborators |
|---|---|
| Store user info (name, email, optional phone) | ProfileRepository |
| Associate a stable device identity to the user profile | DeviceIdentityService, ProfileController |
| Store role flags (entrant/organizer/admin) used for permission gating | PathosRoleGate, ProfileRepository |
| Store notification preferences (opt-in/opt-out) | NotifyPreferences, PathosNotifyService |
| Maintain participation history (joined/selected/accepted/declined) | WaitListRepository, EventRepository |

## WaitListRecord

| Responsibilities | Collaborators |
|---|---|
| Represent a user’s participation in an event (waiting/invited/accepted/declined/cancelled) | WaitListRepository, EventRepository |
| Store join metadata (join time + optional join location) | GeoAuditLog, GeoService |
| Support state transitions driven by the lottery process | PathosRaffleService |
| Provide organizer views of entrants by status | OrganizerLotteryController |
| Provide entrant-facing selection/status information | EventController, ProfileController |

## NotificationRecord

| Responsibilities | Collaborators |
|---|---|
| Record notification deliveries (type, eventId, recipientId, time) | NotificationLogRepository |
| Support admin review/auditing of notifications | AdminModerationController |
| Support debugging (evidence that a notification was sent) | PathosNotifyService |
| Support filtering by event/recipient/type | NotificationLogRepository |
| Enable future “in-app notification history” view | ProfileController |

---

# Firebase / Storage (Persistence Layer)

## EventRepository

| Responsibilities | Collaborators |
|---|---|
| Create/read/update events in Firestore | FirestoreGateway, OrganizerEventController |
| Provide event browsing queries (entrant/admin) | EventController, AdminModerationController |
| Persist event rule changes (window, capacity, geo requirement) | OrganizerEventController, GeoJoinPolicy |
| Remove events (and associated records as designed) | AdminModerationController, PosterService |
| Provide event lookup for QR scans | BeaconQrService |

## ProfileRepository

| Responsibilities | Collaborators |
|---|---|
| Create/read/update/delete profiles | ProfileController |
| Provide role and preferences for access control | PathosRoleGate |
| Support admin browsing and removal of profiles | AdminModerationController |
| Provide contact fields for roster export | CsvExportService |
| Support deviceId → profile lookup | DeviceIdentityService |

## WaitListRepository

| Responsibilities | Collaborators |
|---|---|
| Add/remove a user’s participation for an event | WaitingListController |
| Query counts and lists by status (waiting/invited/accepted/etc.) | EventController, OrganizerLotteryController |
| Persist state transitions (invited → accepted/declined, etc.) | PathosRaffleService |
| Enforce “no duplicate join per user/event” at storage level | DeviceIdentityService |
| Provide final roster data for export | CsvExportService |

## ImageStorageRepository

| Responsibilities | Collaborators |
|---|---|
| Upload and fetch poster image assets (Firebase Storage) | PosterService |
| Replace/update poster images | PosterService, OrganizerEventController |
| Delete poster images (admin moderation or event removal) | AdminModerationController, PosterService |
| Return stable image references/URLs to display | PosterService |
| Support cleanup when an event is removed | EventRepository, PosterService |

## NotificationLogRepository

| Responsibilities | Collaborators |
|---|---|
| Persist NotificationRecord entries | PathosNotifyService |
| Query logs for admin auditing | AdminModerationController |
| Filter logs by event/recipient/type | AdminModerationController |
| Provide evidence for “notification was sent” | PathosNotifyService |
| Support future “in-app notifications inbox” | ProfileController |

---

# Core Services (Feature Logic)

## DeviceIdentityService

| Responsibilities | Collaborators |
|---|---|
| Provide stable device-based identity (no username/password) | ProfileRepository |
| Link deviceId to a profile (create if needed) | ProfileController |
| Prevent duplicate waiting list joins for the same event | WaitingListController |
| Provide identity lookups to other services/controllers | PathosRoleGate, BeaconQrService |
| Support future privacy-safe identifiers if needed | ProfileRepository |

## PathosRoleGate

| Responsibilities | Collaborators |
|---|---|
| Determine current user role (entrant/organizer/admin) | ProfileRepository |
| Enforce organizer/admin-only actions | Organizer controllers, AdminModerationController |
| Centralize permission checks across the app | All controllers |
| Provide reusable “canEditEvent(eventId)” checks | EventRepository |
| Support future role extensions/policies | — |

## BeaconQrService *(QR generation + scan resolution)*

| Responsibilities | Collaborators |
|---|---|
| Generate a promotional QR payload for an event | EventRepository |
| Decode scanned QR payload into an eventId | QrPayloadCodec, EventRepository |
| Validate the scanned code points to an existing event | EventRepository |
| Support “scan → view details → join waiting list” flow | EventController, WaitingListController |
| Support QR regeneration on republish (if needed) | OrganizerEventController |

## GeoJoinPolicy

| Responsibilities | Collaborators |
|---|---|
| Represent whether an event requires geo verification | EventRepository, Event |
| Evaluate whether a join attempt satisfies geo rules | GeoService, WaitingListController |
| Keep geo rule logic consistent across join flows | WaitingListController |
| Allow organizer to enable/disable requirement | OrganizerEventController |
| Provide rule explanation text (optional) | EventController |

## GeoService

| Responsibilities | Collaborators |
|---|---|
| Capture join location when user joins waiting list (if enabled) | WaitingListController |
| Store join-location data for organizer map view | GeoAuditLog, OrganizerWaitListController |
| Enforce requirement through GeoJoinPolicy | GeoJoinPolicy |
| Provide map-friendly location summaries (privacy-aware) | OrganizerWaitListController |
| Fail gracefully when location is unavailable | WaitingListController |

## PathosRaffleService *(pooling/lottery engine)*

| Responsibilities | Collaborators |
|---|---|
| Select N entrants from waiting list when registration closes | WaitListRepository, RandomSource |
| Issue invitations and update participation state | WaitListRepository, WaitListRecord |
| Handle accept/decline transitions and draw replacements | WaitListRepository |
| Trigger notifications when lottery state changes | PathosNotifyService |
| Provide invited/accepted/cancelled/final lists to organizer | OrganizerLotteryController |

## PathosNotifyService *(notifications + logging)*

| Responsibilities | Collaborators |
|---|---|
| Notify entrants when invited (win) or not selected (lose) | NotificationLogRepository |
| Send organizer broadcasts (waiting/selected/cancelled) | OrganizerLotteryController |
| Respect user opt-out preferences | NotifyPreferences, UserProfile |
| Persist a log record for each notification delivered | NotificationLogRepository |
| Provide admin-readable audit trail | AdminModerationController |

## CsvExportService

| Responsibilities | Collaborators |
|---|---|
| Export final accepted roster for an event as CSV | WaitListRepository, EventRepository |
| Pull entrant contact info for export (if included) | ProfileRepository |
| Format consistent CSV columns | CsvFormatter |
| Enforce organizer permission before export | PathosRoleGate |
| Optionally export cancelled list | WaitListRepository |

## PosterService

| Responsibilities | Collaborators |
|---|---|
| Upload poster image and attach reference to an event | ImageStorageRepository, EventRepository |
| Replace/update poster image for an event | ImageStorageRepository, EventRepository |
| Provide poster reference/URL for event details UI | EventController |
| Delete poster on admin removal or event deletion | AdminModerationController, ImageStorageRepository |
| Validate file type/size constraints | FilePolicy |

---

# Controllers (Thin Coordination Layer)

## EventController

| Responsibilities | Collaborators |
|---|---|
| Provide event browsing and event details data to UI | EventRepository |
| Determine and expose registration status (open/closed) | Event |
| Apply basic filtering (interests/availability) | EventFilterService |
| Support QR landing page event display | BeaconQrService |
| Provide entrant-facing counts/status summary | WaitListRepository |

## WaitingListController

| Responsibilities | Collaborators |
|---|---|
| Join waiting list for an event | WaitListRepository |
| Leave waiting list for an event | WaitListRepository |
| Prevent duplicate joins for same event | DeviceIdentityService |
| Capture join metadata (time + optional location) | GeoService |
| Provide waiting list counts to UI | WaitListRepository |

## ProfileController

| Responsibilities | Collaborators |
|---|---|
| Create and update user profile information | ProfileRepository |
| Delete profile (entrant request) | ProfileRepository |
| Toggle notification preferences (opt-in/opt-out) | PathosNotifyService |
| Provide profile history data (past events/status) | WaitListRepository |
| Connect device identity to profile | DeviceIdentityService |

## OrganizerEventController

| Responsibilities | Collaborators |
|---|---|
| Create/publish and update event settings | EventRepository |
| Configure registration period and capacity | EventRepository |
| Enable/disable geolocation requirement | GeoJoinPolicy, EventRepository |
| Generate promotional QR after publish | BeaconQrService |
| Attach/update poster | PosterService |

## OrganizerWaitListController

| Responsibilities | Collaborators |
|---|---|
| View entrants on waiting list by status | WaitListRepository |
| View waiting list count and basic stats | WaitListRepository |
| View join-location map (optional) | GeoService |
| Filter/sort entrants list for organizer needs | WaitListRepository |
| Provide quick access to invited/accepted/cancelled lists | OrganizerLotteryController |

## OrganizerLotteryController

| Responsibilities | Collaborators |
|---|---|
| Configure draw size and trigger lottery draw | PathosRaffleService |
| View invited/cancelled/final lists | WaitListRepository |
| Cancel entrants who did not sign up (if supported) | PathosRaffleService |
| Export final roster as CSV | CsvExportService |
| Send group notifications (waiting/selected/cancelled) | PathosNotifyService |

## AdminModerationController

| Responsibilities | Collaborators |
|---|---|
| Remove events and associated assets/records | EventRepository, PosterService |
| Remove profiles | ProfileRepository |
| Remove images | ImageStorageRepository |
| Browse events/profiles/images | Repositories |
| Review notification logs | NotificationLogRepository |

---