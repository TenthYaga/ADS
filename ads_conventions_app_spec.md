# ADS Conventions App — Product & Technical Specification

> [!NOTE]
> Grounded in the uploaded **ADS Chicago 2026** program (`Wed Nov 25 – Sun Nov 29, 2026`, Sheraton Grand Chicago Riverwalk + offsite outings). **Explicitly out of scope:** meal tickets and general room-capacity tracking.

---

## 1. Goals & Core Principles

1. **Effortless Program Discovery:** Attendees immediately see sessions relevant to their age group plus all-ages (common) events, with simple filters for tracks (`CORA`, `Fitness`, etc.) and days.
2. **Peace of Mind for Families:** Every family member can see every other family member’s schedule at a glance, including support for children who share a parent’s email address.
3. **Fair First-Come, First-Served (FCFS) Pre-Registration:** Activities requiring limited spots enforce atomic FCFS registration, **auto-confirm** waitlists, and configurable parent/child participation rules.
4. **Reliable, Targeted Communication:** Organizers can message all attendees, specific age groups (or sub-groups), **parents of an age group**, or activity registrants/waitlists—with urgent alert priority and email fallback.
5. **Multi-Generational Accessibility:** Works smoothly for teens on phones, parents juggling kids, and seniors who prefer larger text or printable daily schedules.

---

## 2. User Roles & Permissions

| Role | Capabilities |
| :--- | :--- |
| **Attendee (Adult / Teen / Kid)** | Browse program, build personal schedule, pre-register for eligible FCFS activities, view **all linked family members’** schedules, receive targeted messages. |
| **Parent / Guardian** | Same as Attendee, plus can select sessions, pre-register/cancel FCFS activities, and (in Phase 3) handle room check-in/pickup on behalf of linked children below the management age threshold. |
| **Track Coordinator** *(Admin subset)* | Manage sessions, FCFS waitlists, participant CSV exports, and targeted broadcasts **scoped to their assigned track/age group** (e.g., `ADT Teens`, `Kids`, `CORA`). |
| **Convention Admin** | Full access: import program spreadsheets, import/edit attendee & family roster, configure age groups & FCFS rules, send broadcasts to any segment, view delivery stats. |

---

## 3. Age Groups, Sub-Groups & Tracks

### 3.1 Finalized Age Group Hierarchy (Non-Overlapping)

| Primary Group | Age Range | Sub-Groups in Schedule |
| :--- | :--- | :--- |
| **Baby** | `0–3` | `under 4` |
| **Kids** | `4–11` | `4–8`, `9–11`, `4–8 & 9–11` |
| **Teens (ADT)** | `12–17` | `12–14`, `15–17`, `12–17` |
| **Young Adults (ADYA)** | `18–39` | `18+`, `21+`, `30+`, `All ADYA` |
| **Adults** | **`40+`** | `Adults`, `Adults/ADYA` |
| **All Ages (Common)** | All | `All` |

> [!IMPORTANT]
> **Boundary rule finalized:** Young Adults (`ADYA`) covers **18–39**, and **Adults starts at 40+**. Any imported rows tagged `Adults 39+` from the raw spreadsheet are normalized to `Adults 40+` on import (with an admin preview warning before saving).

### 3.2 Secondary Tracks & Modifiers
* **Categories / Tracks:** `All`, `Baby`, `Kids`, `ADT (Teens)`, `ADYA`, `Adults`, `Ladies`, `CORA`, `Fitness`.
* **Audience Modifiers:** `Ladies`, `Men`, `21+`, `30+`, `Adults & Young Adults`.
* **Optional Flags:** `Pre-Registration Required (FCFS)`, `Priced Separately` (with optional external payment/info link), `Offsite Outing`.

---

## 4. Functional Requirements

### 4.1 Authentication & Shared-Email Family Identity
* **Primary Key:** Each attendee is uniquely identified by **`attendee_id`**—**never** by `email`.
* **Shared Emails Supported:** Multiple family members (e.g., parents and young children) may share the exact same email address.
* **Frictionless Sign-In:** Passwordless **email magic link** or **Google Sign-In** matched against the registration roster email.
* **Profile Switcher:** If a signed-in email matches multiple attendees in a family, the user lands on a **“Who is using this device?”** profile picker (persisted locally with one-tap switching in the header).
* **Child Privacy:** Minor profiles (`age < 18`) are **never** shown in public directories or searchable by anyone outside their family and authorized admins/coordinators.

### 4.2 Program Discovery & Personal Schedule
* **Convention Day Clock:** Day rollover occurs at **4:00 AM** local time (`America/Chicago`), so late-night events (`12:00 AM–2:00 AM`, e.g., Hospitality Suite, YANO) stay grouped under the night they belong to.
* **Smart Default View:** On first visit, the Program defaults to the active profile’s **eligible age group + sub-group + All Ages (Common)** sessions. A single toggle switches to **Browse Full Program**.
* **Filters:** Day (`Wed`–`Sun`), Age Group / Sub-Group, Category (`CORA`, `Fitness`, etc.), Modifier (`Ladies`, `Men`, `21+`, `30+`), `Offsite Only`, and `FCFS Pre-Registration`.
* **Session Detail Card:**
  * Title, description, speakers/leads, category & age badges.
  * **On-site:** Assigned hotel room/floor with quick tap to static/interactive venue map.
  * **Offsite Outing:** `is_offsite` badge, external venue name/address, `map_url`, **Meetup Point** (e.g., *Lobby*), and **Departure Time** (e.g., *Meet 9:30 AM, leave by 10:00 AM*).
  * Optional `Priced Separately` notice/link.
* **My Schedule:**
  * One-tap bookmarking for regular/common sessions.
  * Real-time **time-conflict warning** when adding or pre-registering for overlapping items.
  * Pre-session reminders (configurable, default **15 min before start**).
  * One-tap `.ics` **Add to Calendar** export.
* **Offline-First Caching:** Cache the full schedule, personal/family schedules, venue map, and Essentials Hub locally so attendees can check everything in ballrooms with poor Wi-Fi.

### 4.3 Family Hub
* **Full Family Schedule Visibility:** **All members of a family** can view every other family member’s bookmarked sessions and confirmed/waitlisted FCFS activities.
* **“Where Is Everyone?” Live View:** Side-by-side timeline grouped by time slot (color-coded per family member), highlighting the **current** and **next** block.
* **Shared-Moment Highlights:** Automatically flags common events (Welcome Dinner, Thanksgiving Dinner, Druze Market, Family Outing) and free windows where the whole family is unscheduled.
* **Age-Based Action Rights:**
  * *View:* Every family member can **view** all family members’ schedules.
  * *Manage:* Parents/guardians can add/remove sessions and submit/cancel FCFS pre-registrations for linked children (default management cutoff: `age < 13`, configurable by admin).
  * *Optional Phase 3:* Kids’ room QR/PIN check-in & authorized pickup log showing arrival/pickup status and authorized guardians.

### 4.4 First-Come, First-Served (FCFS) Activity Pre-Registration
Only sessions marked `type = activity` with `pre_reg_enabled = true` enforce spot limits.

* **Status Badges:**
  * `Open (X spots left)`
  * `Registered`
  * `Waitlist (#N)`
  * `Not Eligible (age)` *(shows reason clearly)*
  * `Closed` *(before `reg_opens_at` or after `reg_closes_at`)*
* **Atomic Spot Reservation:** Performed in a server-side database transaction so simultaneous requests for the final spot never double-book. Excess requests enter the waitlist ordered strictly by server timestamp (`created_at`).
* **Auto-Confirm Waitlist Promotion:**
  * When a `confirmed` participant cancels (or is removed by an admin), the **#1 `waitlisted` person** is **immediately auto-promoted to `confirmed`** within the same transaction.
  * An automatic push + email notification is sent immediately to the promoted attendee (and their parent/guardian if a minor) confirming their spot.
* **Configurable Parent/Child Participation (Per Activity):**
  * `allow_parent_guardian` (`boolean`): When `true`, a parent/guardian can register alongside their eligible child (e.g., Family Outing, selected Kids events). When `false`, registration is restricted strictly to the activity’s allowed age group(s).
  * `parent_counts_toward_cap` (`boolean`): Controls whether an accompanying parent consumes one of `max_spots` or rides alongside the child’s spot.
* **Batch Family Registration:** From an activity card or Family Hub, a parent can check off multiple eligible family members (and themselves if allowed) and submit together—each slot is granted strictly FCFS.
* **Anytime Cancellation:** No cancellation cutoff—attendees (or parents for children under 13) can cancel anytime, immediately triggering auto-confirm waitlist promotion.
* **Default Pre-Configured FCFS Activities (2026):** `ADYA Olympics` and `Teen Olympics` start with FCFS pre-registration enabled; admins can enable/disable it on any other activity.
* **Conflict Warning:** Shows a non-blocking warning before confirmation if the activity overlaps an existing item on the attendee’s schedule.

### 4.5 Targeted Messaging & Alerts
* **Audience Targeting:**
  * All Attendees
  * Specific Age Group(s) or Sub-Group(s) (e.g., `Kids 9–11`, `Teens 12–14`, `ADYA 30+`, `Adults 40+`)
  * **Parents/Guardians of an Age Group** (e.g., notify parents of `Kids 4–8` about a room change)
  * Activity **Confirmed Registrants** or **Waitlist**
  * Specific Category/Track followers or bookmarkers (e.g., `CORA`)
  * Specific Family(ies)
* **Priority Tiers:**
  * `Standard` (daily morning recaps, activity reminders)
  * `Urgent` (room changes, bus departure changes, weather/safety alerts — pinned banner at top of app + immediate push)
* **Multi-Channel Delivery:** In-app inbox + push notifications, with **email fallback** (and optional deduplication when family members share an email address so parents receive one clean digest instead of duplicates).
* **Scheduled Broadcasts & Log:** Queue announcements in advance; track sent timestamp, recipient count, open rate, and delivery failures.

### 4.6 Venue, Essentials & Community
* **Venue Map:** Floor plans for Sheraton Grand Chicago meeting rooms (`Ballrooms 1–10`, `Michigan AB`, `Gold Coast`, `Pullman`, `Columbus AB`, `Superior AB`, `Wrigleyville`, `Fountainview`, `Chi Bar`, `Hotel Pool`, `Registration Desk`).
* **Essentials Hub:** FAQ, dress codes, shuttle/bus info, quiet/reflection rooms, parking, help desk & first-aid contacts.
* **Accessibility:** **Large Text / High Contrast** toggle persisted per device, plus **Printable Daily Schedule (PDF)** export for attendees who prefer paper.
* **Phase 2 Community & Engagement Extras:** Session ratings & feedback, opt-in **adult-only** networking directory, questions to the convention administrators, and **Session Check-In (one-tap prompt + room QR codes — `13+` only)**:
  * **Eligible groups:** Available **only** to the 3 focus groups—**ADT (`13–17`)**, **ADYA (`18–39`)**, and **Adults (`40+`)**. **Not available for attendees under 13.**
  * **One-tap prompt:** Gentle in-app prompt on Home / My Schedule around session start time (*“In [Session]? Tap to check in”*).
  * **Room QR code:** Static printable QR code per room for walk-ins; server matches the scan to whichever session is currently active in that room.
  * **Non-intrusive & ephemeral:** Strictly manual tap/scan (no GPS or background tracking). Check-ins **auto-expire** when the session ends (or on manual *Check out*).
  * **Visibility by age:** **ADT (`13–17`)** visible to family + opt-in to peers in `ADT (13–17)` only (never adults outside the family); **ADYA (`18–39`)** and **Adults (`40+`)** opt-in (*Family only* vs. *My age group / friends*).
* **Phase 3 Safety, Media, Social & Wayfinding Extras:**
  * Kids’ room QR/PIN check-in & authorized pickup log *(under Family Hub)*, interactive floor-plan routing, and **moderated photo wall/gallery** (when a photo post is published/approved, automatically send an in-app/push message to the respective age group—or **All Ages** for common posts—with a direct link to the post; rate-limited/batched to avoid spam).
  * **Opt-In Mini Profiles (`13+`):** Attendees aged `13+` can add info about themselves to break the ice within their age group (display name—defaulting to *First Name + Last Initial* for minors `13–17`—chapter/city, short bio, interest tags, and a **multiple-choice field to select which conventions they’ve attended in the past 5 years**, with entries **pre-populated by an admin**). Strictly excludes email, phone number, address, and external social handles for minors.
  * **Age-Group Group Chat (`13+`):** Group chat **only** (no 1-on-1 DMs), strictly isolated by age group: **single room for Teens (`13–17`)**, one room for **ADYA (`18–39`)**, and one room for **Adults (`40+`)**. Requires first-time acceptance of community guidelines, rate limits spam, and automatically archives rooms as read-only after the convention ends.
  * **Flagging, Auto-Hide & Moderation:** Any message can be flagged with a quick reason (`Inappropriate`, `Harassment / Bullying`, `Spam`, `Personal Info`, `Other`). Messages receiving **2 unique flags** are **automatically hidden** pending admin review. Admins can dismiss the flag, **remove the message**, or **block the sender from chat** (blocked senders keep full access to their **schedule, Activities, and alerts**).

### 4.7 Admin Console & Spreadsheet Importer
* **Program Spreadsheet Importer (`.xlsx` / `.csv`):**
  * Maps directly to the existing ADS column format: `Day`, `Date`, `Start`, `End`, `Session`, `Age group`, `Category`, `Ages`, `Room (assigned)`, `Room in original program / notes`, `Set-up`.
  * **Dry-run preview & normalization:** Flags minor typos (`ADAY` → `ADYA`), room-name variants (`SHERATON BALLROOMS 1 -2-3` variants), and age-boundary overlaps (`Adults 39+` → `Adults 40+`) before committing.
* **Roster & Family Importer (`.csv`):**
  * Imports `name`, `email`, `age`, `family_id`, `family_name`, and relationship role (`parent` / `child` / `spouse` / `adult_member`).
  * Allows multiple attendees with the same `email`.
* **FCFS Activity Manager:** Toggle pre-registration, set `max_spots`, open/close times, `allow_parent_guardian`, `parent_counts_toward_cap`, view/export participant & waitlist rosters, manually promote/remove participants.
* **Messaging Center:** Compose, target, preview recipient count (including parent-email dedup count), schedule, and send broadcasts.
* **Phase 2 Registration / Interest Heat Map (Admin-Only):** Aggregated matrix of sessions (or rolled up by category/track and filtered by day) vs. the **3 main age groups** (**Teens**, **ADYA 18–39**, **Adults 40+**) with an optional toggle for **Baby (0–3)**, **Kids (4–11)**, and sub-groups. Supports switching between **raw count** and **% of age group**, clicking cells for the `bookmarked` / `confirmed` / `waitlisted` breakdown, an optional **“Planned vs. Checked In”** overlay from session check-ins, and never exposes minor names publicly.
* **Phase 3 Chat Moderation Queue & Past Conventions Manager:** Review flagged/auto-hidden messages with surrounding context, dismiss flags, remove messages, block/unblock senders from chat, inspect moderation audit log, and manage the pre-populated **Past 5 Years Conventions** list used in attendee profiles.

### 4.8 Phase 4: Wild Apricot CRM Integration & Non-Attendee Member View
* **Wild Apricot Single Source of Truth:** Sync member identity, family bundles, chapter/city, membership status, and convention registration records from **Wild Apricot** via API / OAuth (replacing manual CSV imports).
* **Unique CRM Profile Strategy (Family Bundles):**
  * Assign each family member a unique `external_crm_id` (`wild_apricot_contact_id`) so convention history carries forward seamlessly year to year (including aging up from `Teens` → `ADYA` → `Adults`).
  * **Kids (`0–12`):** Remain linked contacts under the parent’s Wild Apricot bundle—no independent email or login required (consistent with strict `< 13` rule).
  * **Teens (`13–17`):** Have a unique CRM contact ID with optional app login once parental consent is captured; billing and membership administration stay with the parent bundle admin.
* **Automatic Convention History:** Automatically populate each member’s past conventions attended from Wild Apricot registration records (replaces manual self-selection).
* **Non-Attendee Member Access (Read-Only Highlights):**
  * **Can view:** Public convention schedule, approved **`ALL`-ages photo wall posts**, official highlights/recaps, and general ADS announcements.
  * **Cannot view:** Live age-group chat rooms (especially `Teens 13–17`), teen/minor mini-profiles, attendee-only/age-specific photos, Activities registration, or any individual/family schedules.

---

## 5. Data Model

```mermaid
erDiagram
    FAMILY ||--o{ ATTENDEE : contains
    FAMILY ||--o{ FAMILY_LINK : defines
    ATTENDEE ||--o{ FAMILY_LINK : participates
    AGE_GROUP ||--o{ ATTENDEE : classifies
    ATTENDEE ||--o| ATTENDEE_PROFILE : has
    CONVENTION_OPTION }o--o{ ATTENDEE_PROFILE : selected_in
    SESSION ||--o| ACTIVITY_CONFIG : extends
    SESSION ||--o{ REGISTRATION : has
    ATTENDEE ||--o{ REGISTRATION : holds
    MESSAGE ||--o{ MESSAGE_DELIVERY : dispatches
    ATTENDEE ||--o{ MESSAGE_DELIVERY : receives
    CHAT_ROOM ||--o{ CHAT_MESSAGE : contains
    ATTENDEE ||--o{ CHAT_MESSAGE : sends
    CHAT_MESSAGE ||--o{ CHAT_FLAG : flagged_by
    ATTENDEE ||--o{ CHAT_BLOCK : restricted_by
    ATTENDEE ||--o{ PHOTO_POST : uploads
    PHOTO_POST }o--o| MESSAGE : notifies
    SESSION ||--o{ SESSION_CHECK_IN : records
    ATTENDEE ||--o{ SESSION_CHECK_IN : checks_in
```

| Entity | Key Fields |
| :--- | :--- |
| **`Family`** | `id`, `family_name`, `created_at` |
| **`Attendee`** | `id` (PK), `external_crm_id` *(nullable, maps to Wild Apricot Contact ID)*, `family_id` (FK), `name`, `email` *(non-unique)*, `age`, `primary_group_id`, `sub_group_label`, `role` (`attendee` / `coordinator` / `admin`), `is_registered_for_convention` *(boolean — separates active attendees from non-attendee members)*, `scoped_tracks[]`, `accessibility_prefs`, `push_tokens[]` |
| **`FamilyLink`** | `id`, `family_id`, `attendee_a_id`, `attendee_b_id`, `relationship` (`parent_of` / `child_of` / `spouse` / `sibling`), `can_manage` (`boolean`, default `true` for parent → child under management age) |
| **`AgeGroup`** | `id`, `code` (`BABY`, `KIDS`, `TEENS`, `ADYA`, `ADULTS`, `ALL`), `label`, `min_age`, `max_age` (`ADYA`: 18–39, `ADULTS`: 40–120) |
| **`Session`** | `id`, `title`, `type` (`session` / `common` / `activity`), `convention_day`, `start_at`, `end_at`, `category` (`CORA`, `Fitness`, etc.), `allowed_age_codes[]`, `sub_age_labels[]`, `modifiers[]` (`Ladies`, `Men`, `21+`, `30+`), `room_name`, `is_offsite`, `venue_address`, `map_url`, `meetup_point`, `departure_time`, `priced_separately`, `external_url`, `notes`, `description`, `speakers[]` |
| **`ActivityConfig`** | `session_id` (PK/FK), `pre_reg_enabled`, `max_spots`, `confirmed_count` *(server-maintained)*, `waitlist_enabled`, `reg_opens_at`, `reg_closes_at`, `allow_parent_guardian`, `parent_counts_toward_cap` |
| **`Registration`** | `id`, `session_id`, `attendee_id`, `registered_by_attendee_id`, `is_accompanying_parent`, `status` (`bookmarked` / `confirmed` / `waitlisted` / `cancelled`), `created_at` *(strict FCFS ordering)*, `promoted_at`, `cancelled_at` |
| **`SessionCheckIn`** *(Phase 2, `13+` only — ADT, ADYA, Adults)* | `id`, `session_id`, `attendee_id`, `method` (`prompt` / `room_qr`), `visibility` (`family_only` / `age_group` / `friends`), `checked_in_at`, `expires_at` *(auto-set to session `end_at`)*, `checked_out_at` |
| **`Message`** | `id`, `title`, `body`, `priority` (`standard` / `urgent`), `target_type` (`all` / `age_group` / `parents_of_age_group` / `session_confirmed` / `session_waitlist` / `category` / `family`), `target_values[]`, `channels[]` (`in_app`, `push`, `email`), `deep_link_url` *(optional)*, `scheduled_for`, `sent_at`, `created_by` |
| **`MessageDelivery`** | `id`, `message_id`, `attendee_id`, `email_used`, `channel`, `status` (`queued` / `sent` / `delivered` / `failed` / `deduplicated`), `read_at` |
| **`AttendeeProfile`** *(Phase 3, `13+`)* | `attendee_id` (PK/FK), `display_name`, `chapter_city`, `bio`, `interests[]`, `attended_convention_ids[]` *(multi-select)*, `profile_visible`, `chat_guidelines_accepted_at` |
| **`ConventionOption`** *(Phase 3)* | `id`, `year`, `city`, `label` *(e.g., `Chicago 2026`)*, `is_active`, `created_by` *(admin-managed past 5 years list)* |
| **`ChatRoom`** *(Phase 3)* | `id`, `age_group_code` (`TEENS` / `ADYA` / `ADULTS`), `name`, `status` (`open` / `read_only` / `archived`), `opens_at`, `closes_at` |
| **`ChatMessage`** *(Phase 3)* | `id`, `room_id`, `sender_id`, `body`, `status` (`visible` / `auto_hidden` / `removed`), `unique_flag_count`, `created_at`, `removed_by`, `removed_at` |
| **`ChatFlag`** *(Phase 3)* | `id`, `message_id`, `reporter_id`, `reason`, `status` (`open` / `dismissed` / `actioned`), `created_at`, `reviewed_by`, `reviewed_at` |
| **`ChatBlock`** *(Phase 3)* | `id`, `attendee_id`, `room_id` *(nullable = all rooms)*, `reason`, `blocked_by`, `created_at`, `unblocked_at` |
| **`PhotoPost`** *(Phase 3)* | `id`, `author_id`, `audience_age_code` (`TEENS` / `ADYA` / `ADULTS` / `ALL`), `caption`, `media_url`, `moderation_status` (`pending` / `approved` / `removed`), `notified_message_id` *(FK → `Message`)*, `created_at`, `approved_at` |

---

## 6. Key Edge Cases & Acceptance Criteria

1. **Last-spot race condition:** Two simultaneous requests for `max_spots = 20` when 19 spots are filled → exactly one succeeds as `confirmed`, the other becomes `waitlisted` (#1). Zero overbooking.
2. **Auto-confirm promotion:** When 1 of 20 `confirmed` participants cancels at any time, the earliest `waitlisted` entry (`ORDER BY created_at ASC`) transitions to `confirmed` in the same transaction, `confirmed_count` stays accurate, and a notification is dispatched immediately.
3. **Accompanying parent rule:** If `allow_parent_guardian = true` and `parent_counts_toward_cap = false`, registering a parent alongside a child creates a linked `confirmed` record marked `is_accompanying_parent = true` without decrementing available spots; if the child cancels, the parent’s accompanying registration is prompted/auto-cancelled too.
4. **Shared-email broadcasts:** When a message targets `Parents of Kids 4–8` (or `All`) and two kids share a parent’s email, the parent receives **one** email notification referencing both children rather than duplicates.
5. **Midnight rollover:** Events starting between `12:00 AM` and `3:59 AM` (e.g., Hospitality Suite `12:00 AM–2:00 AM`) render under the preceding **Convention Day** in both the Program and Family Hub.
6. **Child privacy:** Attempting to fetch another family’s minor profile or schedule returns `403 Forbidden`.
7. **Age-group chat isolation & auto-hide (Phase 3):** Teen (`13–17`) accounts cannot read or post in `ADYA` / `Adults` rooms (enforced server-side). A message flagged by **2 unique users** transitions to `auto_hidden` immediately until reviewed. A `ChatBlock` blocks chat access **only**—schedule, Activities, and alerts remain unaffected.
8. **Photo wall notification (Phase 3):** Only **approved/published** photo posts trigger the automated group message with `deep_link_url` to the post; pending or removed posts never notify attendees.
9. **Non-attendee member boundary (Phase 4):** Members with `is_registered_for_convention = false` receive `403 Forbidden` for live age-group chat rooms, minor profiles, attendee-only photos, Activities registration, and personal/family schedules; they can access only the public schedule, approved `ALL`-ages photo posts, and general announcements.
10. **Ephemeral session check-ins (Phase 2, `13+` only):** Session Check-In is disabled (and returns `403 Forbidden` server-side) for `age < 13`; it applies solely to **ADT (`13–17`)**, **ADYA (`18–39`)**, and **Adults (`40+`)**. Active check-ins auto-expire at session `end_at` (or on manual *Check out*), and `ADT (13–17)` opt-in sharing is scoped strictly to `ADT (13–17)`.

---

## 7. Phased Rollout Plan

| Phase | Scope |
| :--- | :--- |
| **MVP (Year 1 Core)** | Magic-link / Google Sign-In with shared-email profile switcher, full age-filtered Program + Tracks (`CORA`, `Fitness`, etc.) + 4:00 AM Convention Day clock, Offsite Outing cards, My Schedule with conflicts & offline cache, **Family Hub** (full family visibility + parent management), **FCFS Pre-Registration** with atomic caps, auto-confirm waitlists & per-activity parent/child toggle, **Admin Console** (`.xlsx`/CSV importers, FCFS manager, targeted messaging with push/email fallback), Essentials Hub + venue map, Large Text mode. |
| **Phase 2 (Community & On-Site Polish)** | Session ratings & feedback, opt-in adult-only networking directory, questions to the convention administrators, track-coordinator scoped admin roles, **session check-in (`13+` only: ADT, ADYA, Adults — one-tap prompt + static room QR codes, auto-expiring with opt-in visibility)**, **admin-only registration/interest heat map by age group (count, %, & Planned vs. Checked In overlay)**, printable daily PDF schedules, scheduled morning digest broadcasts, live `.ics` calendar feed subscription. |
| **Phase 3 (Safety, Media, Social & Wayfinding)** | Kids’ room QR/PIN check-in & authorized pickup log, **moderated photo wall/gallery (with auto-message + link to the respective group on publish/approval)**, interactive floor-plan routing, **opt-in `13+` mini profiles (with admin-populated past-5-years conventions multi-select)**, **age-group group chat (`13–17` single room, `18–39`, `40+`)**, **message flagging with auto-hide (2 flags) & admin moderation (remove message / chat-only block)**. |
| **Phase 4 (CRM & Year-Round Community)** | **Wild Apricot CRM sync** (unique `external_crm_id` per family member inside parent-owned bundles, automatic chapter & past-convention history, year-over-year age-group rollover) and **non-attendee member view** (public schedule, approved `ALL`-ages photo highlights, and general announcements only—strictly isolated from live chats, minor profiles, and private schedules). |

---

## 8. Finalized Decisions

1. **Age boundaries:** `ADYA` = **18–39**, `Adults` = **40+** (no overlap).
2. **Parent management cutoff:** **Strict `age < 13`** (parents manage all selections/Activities for ages `0–12`; `13+` self-manage; **all family members** can view every family member’s schedule).
3. **Default FCFS pre-registration activities:** **`ADYA Olympics`** and **`Teen Olympics`** (still toggleable per activity by admins).
4. **Cancellation cutoff:** **Removed** — anytime cancellation with immediate auto-confirm waitlist promotion.
5. **First build step:** Interactive **clickable prototype** (built and hosted on GitHub Pages).
6. **Phase 3 profiles & group chat:** **`13+`** only; **single Teen room (`13–17`)**; **auto-hide after 2 unique flags** pending admin review; **chat-only block** (schedule, Activities, and alerts remain accessible); **multiple-choice past-5-years conventions** field pre-populated by an admin.
7. **Phase 3 photo wall notifications:** Posting/approving a photo on the convention wall automatically sends a message with a direct link to the post to the **respective age group** (or **All Ages** for common posts).
8. **Phase 4 Wild Apricot CRM integration:** Planned for Phase 4 using unique Contact IDs (`external_crm_id`) inside parent-owned family bundles and a read-only highlights view for non-attendee members (`is_registered_for_convention = false`).
9. **Phase 2 Admin Interest Heat Map:** Aggregated count & `% of age group` view across the 3 main groups (`Teens`, `ADYA 18–39`, `Adults 40+`), with optional toggles for `Baby`/`Kids` and sub-groups.
10. **Phase 2 Session Check-In:** **`13+` only** (not available for under 13) — focused on **ADT (`13–17`)**, **ADYA (`18–39`)**, and **Adults (`40+`)**. Non-intrusive manual **one-tap prompt** + **static room QR codes** (no GPS), auto-expiring at session end, with opt-in visibility (`ADT 13–17` peers within `13–17`; `18+` opt-in).
