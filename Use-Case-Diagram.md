# Use Case Diagram

## Campus Buddy System

The diagram below shows all interactions between the three actors and the Campus Buddy system.
Students interact with every core feature after verifying their university email.
Platform Admins moderate content to keep the platform safe.
Supabase handles all authentication and data storage in the background.

<img width="1020" height="686" alt="DiagramWiki" src="https://github.com/user-attachments/assets/575fdde0-fb24-4f9c-aa3f-f7949eb1e58b" />

---

## Actors

| Actor | Description |
|-------|-------------|
| **Student** | Primary user. Registers with a university email and accesses all four core features after verification. |
| **Platform Admin** | Moderates posted content. Can remove inappropriate listings, events, or study group posts. |
| **Supabase (Auth + DB)** | External system. Handles university email verification, session management, and all data storage. |

---

## Use Cases

### Use Case 1: Register Account
*(Issues: #1, #8, #9, #10, #11, #12)*

Students create an account using their official university email address. The system verifies the domain against a list of supported universities and places the student into their campus-specific network. A profile is created with name, major, academic year, and photo.

**Supported domains:** @gmu.edu, @vt.edu, @virginia.edu, @jmu.edu, @vcu.edu, @wm.edu, @odu.edu

> **Use Case 1a: Verify University Email** `<<includes>>`
> Included automatically by both Register Account and Log In. Supabase checks the submitted email domain against the approved list. Unsupported domains are rejected with a clear error message.

---

### Use Case 2: Log In
*(Issues: #1, #13, #14, #15)*

Students log in using their verified university email and password. Supabase Auth manages the session token. Expired sessions redirect the student back to the login page. Students can log out at any time to clear their session.

---

### Use Case 3: Create Study Group
*(Issues: #2, #18, #19)*

Students create a course-specific study group by providing a course code, group name, meeting time, and location. The group is stored in the database and is immediately visible to other verified students at the same university. Only the creator can edit or delete the group.

---

### Use Case 4: Browse & Join Groups
*(Issues: #2, #18, #20)*

Students browse open study groups filtered to their university. Each listing shows the course code, meeting time, and location. Students can join a group with one click, creating a membership record in the database. Joined groups show a Leave button instead.

---

### Use Case 5: Post Campus Event
*(Issues: #3, #21, #22)*

Students post campus events with a title, description, date, time, and location. Events are visible only to verified students at the same university. The event feed is sorted by date so upcoming events appear first.

---

### Use Case 6: Browse & RSVP Events
*(Issues: #3, #21, #22)*

Students browse upcoming events at their university. Clicking RSVP creates an attendance record in the database and updates the RSVP count on the event card. Students can un-RSVP at any time.

---

### Use Case 7: List Textbook for Sale
*(Issues: #4, #23, #24)*

Students list a textbook for sale by providing a course code, book title, price, and condition. The listing is stored in the database and visible only to verified students at the same university. Sellers can mark a listing as sold once the transaction is complete, hiding it from search results.

---

### Use Case 8: Browse & Contact Seller
*(Issues: #4, #23, #24)*

Students browse textbook listings filtered to their university. Listings can be filtered by course code or price. Clicking a listing shows the seller's profile so the buyer can reach out directly to arrange a meetup.

---

### Use Case 9: Moderate Content
*(Issues: #25)*

Platform Admins review reported posts, events, and listings. Admins can remove any content that violates community guidelines regardless of who posted it. Regular students do not have access to moderation controls — this is enforced by Supabase Row Level Security policies.

> **Use Case 9a: Remove Listing** `<<extends>>`
> Extends Moderate Content. Admin removes a specific listing, event, or study group post. The record is deleted from Supabase and no longer appears in any browse view.

---

## Relationships Summary

| Relationship | Type | Description |
|---|---|---|
| Register Account → Verify University Email | `<<includes>>` | Every registration automatically triggers email domain verification |
| Log In → Verify University Email | `<<includes>>` | Every login automatically triggers email domain verification |
| Remove Listing → Moderate Content | `<<extends>>` | Removing a listing is a specific extension of the general moderation action |
| Create Study Group / Post Campus Event | Generalization | Both are specializations of "Create Content" — a verified student posting something new to the platform |

