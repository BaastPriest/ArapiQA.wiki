If data does not sync between devices, use the following troubleshooting workflow across web, mobile, and backend clients.

---

## 1. Web Browser(Chrome DevTools)

* **Network Tab (Network Requests):**
  * Filter requests by HTTP methods (PUT, POST, DELETE, GET) or keywords (sync, favorites).
  * Verify: Was the request sent? What is the response HTTP status code (200 OK, 401 Unauthorized, 500 Internal Error)?
  * Check the Payload (request body) and the Response (server payload).
* **Application Tab (Local Storage):**
  * Check LocalStorage, SessionStorage.
  * Ensure the web client updates local keys after user actions.
* **Console Tab (Log Console):**
  * Look for JavaScript errors (e.g., Uncaught TypeError, Failed to fetch).
  * Check custom developer logs related to sync operations.
---

## 2. Mobile App (Logcat / Xcode)

* **Tools:** Logcat (Android Studio) / Console & Xcode (iOS).
* **Search Keywords in Logs:** sync, favorites, error, network, request
* **What to Check:**
  * Network requests triggered by user actions.
  * Connection failures, JSON parsing errors, and timeout exceptions (SocketTimeoutException).
  * Behavior during Offline ➔ Online transitions: verify whether background tasks (WorkManager / JobScheduler / BGTask) process and send the pending queue.

---

## 3. Backend & Database

* **API Server Logs:** Verify whether the request from the mobile/web client reaches the API controller.
* **Database State:** Check if flags (e.g., is_favorite = true) are updated directly in the database.
* *Common Root Cause:* The client fails to send the request, or the server accepts the payload but fails to persist it to the database.
---

## 💬 What to Ask Developers Before Testing:

1. What specific endpoint handles the synchronization requests?
2. Is a local database used on the client side (e.g., Room, Realm, CoreData), and how is its data refresh handled?
3. Which synchronization model is implemented: real-time (WebSockets), event-driven, manual (Pull-to-refresh), or background sync (scheduled timers)?