> **Goal:** Ensure  that user data is correctly transferred between devices, isn't lost during network outages and handles conflicts predictably.

Relevant for review:
* ⭐ Favorites / Bookmarks
* 🛒 Cart and saved items
* 🕓 Browsing history
* 🎯 Saved Filters and search parameters
* 📘 Learning progress lessons viewed, assignments completed)
* 🔖 Pending / scheduled actions
* 🧾 Recent orders / transactions
* ⚙️ Profile settings, theme and language

---

## 1. Basic Scenarios (Happy Path)

- [ ] **Web ➔ Mobile:** Adding an item on the web is displayed in the mobile app (*Example: Added to favorites on the web - appears on the mobile*).
- [ ] **Mobile ➔ Web:** Adding an item in the mobile app is reflected on the web.
- [ ] **Delete:** Deleting an item on one platform will cause it to disappear on the other.
- [ ] **Instant synchronization:** Data is updated when you re-enter the section or when you Pull-to-Refresh.
- [ ] **Cross-platform:** OS (iOS / Android).

---

## 2. Authorization and Sessions

- [ ] **Isolation of users:** Synchronization is strictly within one account (no leakage of other people's data).
- [ ] **Re-entry:** (*Example:Logged out of my account, came back - my favorites are back*)
- [ ] **Logout:** Local data is cleared/reset.

---

## 3. Offline / Online & Caching

- [ ] **Local Storage:** Actions performed in offline mode are saved to the client's local storage.
- [ ] **Network Restoration:** When the connection is restored, the queue of pending actions is automatically sent to the server.
- [ ] **Extended Offline:** A user works offline for an extended period without logging out ➔ network reconnects ➔ no data is lost.
- [ ] **Connection Loss:** Losing network connectivity right in the middle of a request does not lead to corrupted states.
- [ ] **Conflict Resolution:** If data is modified on two devices while offline, the system handles the conflict predictably (according to business logic/priority).
- [ ] **Cache Clearing:** The app behaves correctly when cache or application data is cleared manually.

---

## 4. Edge Cases & & Non-Standard UI

| Scenario| What to Check / Example | Expected Result |
| :--- | :--- | :--- |
| **Race Condition (Rapid Clicks)** | User clicks the "Like/Folder" button more whan 1 times in a row | No duplicate objects are created (protected by debounce/throttle).. |-
| **Concurrent Edits** | The same entity is open on Web and Mobile, and different edits are made simultaneously | Data is not silently overwritten; priority is given to the last valid request. |
| **Entity Deleted by Admin** | An item is added to "Favorites", but an admin/seller deletes it from the server | Graceful error handling (displays a message or hides the item) without UI crashes. |
| **Bulk Operations** | Adding/deleting 100+(example) items at once | No UI freezes or delays; batch requests are sent properly. |
| **Version Mismatch** | A new feature is deployed on Web, but Mobile is running an older app version | The app does not crash; the older version ignores unknown fields or prompts for an update. |
| **Empty States** | The list is cleared or initially empty | A correct Empty State is displayed (icon, text, CTA button). |
| **Counters** | Item counts in badges/counters (e.g., "Favorites: 4") | Counter values match across all platforms. |

---

## 5. Analytics & Tracking

> 💡 Tip: Verify analytics events prior to or during development. Event tracking bugs can prevent product managers from evaluating feature performance or break ad campaigns.

- [ ] **Event Triggering:** Target events (e.g., favorite_add, favorite_remove) are sent when an item is added or deleted.
- [ ] **Attribute Validation:** Event parameters (category, label, product_id) are passed correctly on both Web and Mobile.
- [ ] **Metric Consistency:** Data values and formats match across platforms.

---

## 6. Feature Toggles & System Notifications

- [ ] **Feature Toggles:** If feature logic is controlled by a flag, it behaves identically when the toggle state is the same on both platforms.
- [ ] **Cross-Platform Push Statuses:** A notification read on a mobile device changes its status to "read" on the Web version.
- [ ] **App Update:** User data is preserved after updating the mobile app via the Store