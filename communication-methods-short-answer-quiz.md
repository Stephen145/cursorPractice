# Short-Answer Quiz: Polling vs. Long-Polling vs. WebSockets vs. Webhooks

Answer each question in 1-3 sentences.

## Questions

1. What is polling, and why can it create unnecessary server load?

2. In polling, what causes delayed updates for users?

3. How does long-polling reduce empty or wasted responses compared with regular polling?

4. After a long-polling request returns data (or times out), what should the client do next to keep receiving updates?

5. What makes WebSockets better than polling for real-time chat or multiplayer games?

6. Name one infrastructure or operational challenge teams should plan for when using WebSockets at scale.

7. What is the purpose of the WebSocket handshake and protocol upgrade step?

8. How are webhooks different from polling in terms of who initiates communication?

9. Why are webhooks usually considered efficient for event-driven integrations (for example, payment status updates)?

10. Why are webhooks not usually enough by themselves to update a browser UI in real time?

11. Give one realistic case where basic polling is still a reasonable choice.

12. Give one security practice that should be implemented for webhook endpoints.

## Answer Key (Sample Responses)

1. Polling is when the client repeatedly sends HTTP requests at fixed intervals to ask for updates. It can overload systems because many requests return no new data.

2. Updates are delayed because the client only checks at the next scheduled interval. A change that happens right after a request may wait until the next poll cycle.

3. Long-polling keeps the request open until new data is available or a timeout occurs. This avoids frequent immediate "no new data" replies.

4. The client should immediately send another long-poll request. This keeps a near-continuous listen loop for future events.

5. WebSockets provide a persistent bidirectional connection, so both server and client can send messages instantly without repeated HTTP request overhead.

6. Teams must handle connection lifecycle concerns such as dropped sockets, reconnection logic, and scaling many concurrent open connections.

7. The handshake starts as HTTP and upgrades to the WebSocket protocol. After upgrade, both sides communicate over one persistent connection.

8. With polling, the client repeatedly asks for updates. With webhooks, the producer server pushes an HTTP request to a receiver endpoint when an event happens.

9. Webhooks send traffic only when relevant events occur, so they avoid constant status-check requests and reduce unnecessary API calls.

10. Webhooks are generally server-to-server notifications, not direct browser channels. The backend must still relay updates to clients (for example via WebSockets, SSE, or client polling).

11. Polling is reasonable for low-frequency updates like checking a report status every few minutes when strict real-time behavior is not required.

12. Verify webhook signatures (or HMAC tokens) to confirm authenticity, and reject requests that fail validation.
