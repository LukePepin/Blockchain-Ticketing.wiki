<html>
<body>
<hr>
<p>This documentation provides a complete guide to the backend and structure of the Blockchain Ticketing project. It explains the server setup, database interactions, blockchain communication, and user interface behavior based on each of those.</p>
<hr>
<h2>Server Overview</h2>
<p>The backend server is built with <strong>Node.js</strong> and <strong>Express.js</strong>, handling HTTP requests related to events, tickets, and users. It communicates with two main external systems:</p>
<ul>
<li>
<p>A <strong>MySQL</strong> database that stores event and user information.</p>
</li>
<li>
<p>A <strong>Blockchain</strong> network through smart contracts for managing digital tickets.</p>
</li>
</ul>
<p>The server listens on <code inline="">localhost:3001</code> and allows frontend connections from <code inline="">localhost:8082</code> via <strong>CORS</strong> settings.</p>
<p>To run the backend, ensure the following:</p>
<pre><code class="language-bash">npm install
npm run startdatabase
</code></pre>
<p>Environment variables like <code inline="">DB_HOST</code>, <code inline="">DB_USER</code>, <code inline="">DB_PASSWORD</code>, and <code inline="">DB_NAME</code> are set in a <code inline="">.env</code> file.</p>
<hr>
<h2>API Endpoints</h2>
<p>Each API route on the server corresponds to a specific functionality:</p>
<hr>
<h3>1. <strong>Add an Event</strong></h3>
<p><strong>Endpoint</strong>: <code inline="">POST /addevent</code></p>
<p>Adds a new event to the system. The request must include the event's name, date, location, the number of tickets, and when tickets open.</p>
<p><strong>Fields</strong>:</p>
<ul>
<li>
<p><code inline="">eventName</code>: Name of the event (e.g., "UConn Men's Basketball vs. Duke").</p>
</li>
<li>
<p><code inline="">eventDate</code>: Date and time of the event (e.g., <code inline="">"2025-04-10 19:00:00"</code>).</p>
</li>
<li>
<p><code inline="">totalTickets</code>: Integer specifying how many tickets are available.</p>
</li>
<li>
<p><code inline="">eventLocation</code>: Venue name (e.g., "Gampel Pavilion").</p>
</li>
<li>
<p><code inline="">ticketsOpen</code>: Date and time when ticket claiming opens.</p>
</li>
</ul>
<p>If the input is valid, the event is inserted into the MySQL <code inline="">events</code> table.</p>
<hr>
<h3>2. <strong>Get All Events</strong></h3>
<p><strong>Endpoint</strong>: <code inline="">GET /api/getEvents</code></p>
<p>Fetches all existing events from the database. This is used by the frontend to display upcoming games and their ticket availability. Each event object returned includes:</p>
<ul>
<li>
<p>Event ID</p>
</li>
<li>
<p>Event name</p>
</li>
<li>
<p>Event date and time</p>
</li>
<li>
<p>Event location</p>
</li>
<li>
<p>Number of total tickets</p>
</li>
<li>
<p>When ticket claiming opens</p>
</li>
</ul>
<hr>
<h3>3. <strong>Claim a Ticket</strong></h3>
<p><strong>Endpoint</strong>: <code inline="">POST /claimticket</code></p>
<p>Allows a user to claim a ticket for a particular event. The request body must include:</p>
<ul>
<li>
<p><code inline="">eventID</code>: ID of the event.</p>
</li>
<li>
<p><code inline="">netID</code>: User’s unique university identifier.</p>
</li>
</ul>
<p>The server checks if the event exists, whether tickets are still available, and whether the user has already claimed a ticket for this event. If everything is valid, it:</p>
<ul>
<li>
<p>Stores the ticket on the blockchain smart contract.</p>
</li>
<li>
<p>Decreases the <code inline="">totalTickets</code> count in the <code inline="">events</code> table of the database.</p>
</li>
</ul>
<p>Duplicate ticket claims are rejected.</p>
<hr>
<h3>4. <strong>View Wallet (Tickets)</strong></h3>
<p><strong>Endpoint</strong>: <code inline="">GET /getWallet</code></p>
<p>Retrieves a list of all <strong>unvalidated</strong> tickets that the user currently owns. The user is identified by their <code inline="">netID</code>, which is hashed before querying the blockchain. Each ticket returned includes:</p>
<ul>
<li>
<p>Event title</p>
</li>
<li>
<p>Event date</p>
</li>
<li>
<p>A QR code string containing ticket ID and hashed NetID.</p>
</li>
</ul>
<p>This information is displayed in the frontend "Wallet" page.</p>
<hr>
<h3>5. <strong>Unclaim a Ticket</strong></h3>
<p><strong>Endpoint</strong>: <code inline="">POST /unclaimticket</code></p>
<p>Reverses a ticket claim if the user no longer wants to attend. The request must provide:</p>
<ul>
<li>
<p><code inline="">eventID</code></p>
</li>
<li>
<p><code inline="">netID</code></p>
</li>
</ul>
<p>It deletes the ticket from the blockchain and increments the total available tickets in the <code inline="">events</code> table of the database.</p>
<hr>
<h3>6. <strong>Verify a Ticket</strong></h3>
<p><strong>Endpoint</strong>: <code inline="">POST /verifyticket</code></p>
<p>Used by event staff to validate a ticket when a user scans their QR code. Once verified:</p>
<ul>
<li>
<p>The blockchain smart contract marks the ticket as validated.</p>
</li>
<li>
<p>The user gains 1 point in the <code inline="">users</code> table of the database.</p>
</li>
</ul>
<p>The system encourages users to attend events by offering points.</p>
<hr>
<h3>7. <strong>Penalize Unverified Tickets</strong></h3>
<p><strong>Endpoint</strong>: <code inline="">POST /penalizeunverified</code></p>
<p>This is an automated background task. After an event has occurred:</p>
<ul>
<li>
<p>The system checks all tickets for that event.</p>
</li>
<li>
<p>If a ticket is not validated (i.e., the user didn't attend), the user loses 1 point.</p>
</li>
<li>
<p>User point totals are never allowed to go below 0.</p>
</li>
</ul>
<p>This promotes accountability by rewarding attendance and penalizing no-shows.</p>
<hr>
<h2>Important Backend Functions</h2>
<ul>
<li>
<p><code inline="">toBytes16(str)</code>: Helper function to convert a string (like a seat designation) into a 16-byte array, needed for blockchain storage formats.</p>
</li>
<li>
<p><code inline="">callWithFailover()</code>: Communicates with blockchain smart contracts, retrying across multiple nodes if a call fails.</p>
</li>
<li>
<p><code inline="">Web3.utils.keccak256()</code>: Hashes NetIDs before sending or querying blockchain data, ensuring user privacy.</p>
</li>
</ul>
<hr>
Got it — here’s the **updated and complete** wiki section with **important features** for both **wallet.vue** and **verify.vue**:

---

# 🖥️ Frontend Overview (Vue.js)

The frontend consists of Vue 3 components that provide users and admins with ticket-related functionality, tightly integrated with the backend API.

---

### `events.vue`

- Displays a **list of upcoming events** dynamically fetched from the server.
- **Filters** events by sports category (e.g., Basketball, Hockey, Soccer).
- **Allows users to claim tickets** when available.
- **Admin feature**: Displays a popup form to **add new events**.

**Important Features:**

- `fetchEvents()`: Sends a `GET` request to `/api/getEvents` to fetch all available events.
- `claimTicket(eventID)`: Sends a `POST` request to `/claimticket` with the event ID and user's NetID to claim a ticket.
- `validateEvent()`: Ensures that event details are correctly filled out before submission.
- `addEvent()`: Sends a `POST` request to `/addevent` to create a new event and reloads the page.
- `toggleSport(sport)`: Handles sport category filtering.
- Displays the **open ticket date** and the **total available tickets** for each event.

---

### `wallet.vue`

Displays all **unvalidated tickets** that a user owns and provides the ability to **unclaim** a ticket if the user decides not to attend the event anymore.

**Important Features:**

- `fetchTickets()`: 
  - Retrieves the current user's NetID from `/api/getNetID`.
  - Fetches all the user's tickets by sending a `GET` request to `/getWallet`.
  - Tickets are displayed with event name, date, and a **QR code** generated dynamically.
- `unclaimTicket(eventID)`:
  - Sends a `POST` request to `/unclaimticket` with the event ID and NetID to unclaim a ticket.
  - After unclaiming, the ticket count for the event is incremented back on the server.
- **QR Code Download**:
  - Users can download the QR code for any ticket by clicking on the QR image.
- Tickets are displayed neatly, sorted by event date, and color-coded using consistent styling.

---

### `verify.vue`

This page is primarily for **event staff**. It allows scanning of ticket QR codes or manual input to **verify** that a user has attended an event.

**Important Features:**

- `handleSubmit(event)`:
  - Reads the user-provided ticket QR code text input (expected format: `eventID$$$hashedNetID`).
  - Fetches the current admin/staff NetID.
  - Sends a `POST` request to `/verifyticket` to mark the ticket as **validated** and add **1 point** to the user's total.
- **Text Input and File Upload**:
  - Although the main method is text input, there is also a file upload field available (file functionality is not yet implemented).
- `closePopup()`:
  - Closes the success popup once the ticket is verified.
- **Popup Feedback**:
  - After successful ticket verification, a popup informs the staff that the operation was completed successfully.
- Clear error handling: If the ticket input is invalid or the ticket verification fails, a helpful alert is shown to the user.
<h2>Security</h2>
<ul>
<li>
<p><strong>NetIDs are hashed</strong> before interacting with the blockchain to protect user identities.</p>
</li>
<li>
<p><strong>Parameterized SQL queries</strong> are used throughout to prevent SQL injection.</p>
</li>
<li>
<p><strong>CORS</strong> only allows frontend requests from <code inline="">localhost:8082</code>, blocking outside access.</p>
</li>
</ul>
<hr>
<h2>System Dependencies</h2>

Package | Purpose
-- | --
express | Web server framework
mysql2 | MySQL database driver
dotenv | Environment variable management
cors | Cross-origin request handling
web3 | Ethereum blockchain communication
vue.js | Frontend framework
axios | HTTP client for frontend-backend communication


<hr>
<h2>Conclusion</h2>
<p>This system offers an efficient, blockchain-backed way to handle event ticketing. It integrates:</p>
<ul>
<li>
<p><strong>Traditional relational databases</strong> (for events and users)</p>
</li>
<li>
<p><strong>Smart contracts</strong> (for secure ticket ownership)</p>
</li>
<li>
<p><strong>Vue frontend</strong> (for a clean user experience)</p>
</li>
</ul>
<p>Tickets are easy to claim, verify, and track, while also encouraging participation through a point system.</p>
<hr>
</body></html><!--EndFragment-->
</body>
</html>