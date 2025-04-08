<html>
<body>
<!--StartFragment--><html><head></head><body><p>Got it — you want it <strong>Markdown</strong>-formatted consistently using <code inline="">#</code>, <code inline="">##</code>, <code inline="">###</code>, and <strong>NOT HTML</strong>.</p>
<p>Here’s your <strong>fully converted and cleaned-up version</strong>:</p>
<hr>
<h1>Blockchain Ticketing System Documentation</h1>
<p>This documentation provides a complete guide to the backend and frontend structure of the Blockchain Ticketing project. It explains the server setup, database interactions, blockchain communication, and user interface behavior.</p>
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
<p>To run the backend:</p>
<pre><code class="language-bash">npm install
npm run startdatabase
</code></pre>
<p>Environment variables like <code inline="">DB_HOST</code>, <code inline="">DB_USER</code>, <code inline="">DB_PASSWORD</code>, and <code inline="">DB_NAME</code> must be set in a <code inline="">.env</code> file.</p>
<hr>
<h2>API Endpoints</h2>
<p>Each API route on the server corresponds to a specific functionality.</p>
<hr>
<h3>1. <strong>Add an Event</strong></h3>
<p><strong>Endpoint</strong>: <code inline="">POST /addevent</code></p>
<p>Adds a new event to the system. The request must include:</p>
<ul>
<li>
<p><code inline="">eventName</code>: Name of the event (e.g., "UConn Men's Basketball vs. Duke")</p>
</li>
<li>
<p><code inline="">eventDate</code>: Date and time of the event (e.g., <code inline="">"2025-04-10 19:00:00"</code>)</p>
</li>
<li>
<p><code inline="">totalTickets</code>: Integer specifying how many tickets are available</p>
</li>
<li>
<p><code inline="">eventLocation</code>: Venue name (e.g., "Gampel Pavilion")</p>
</li>
<li>
<p><code inline="">ticketsOpen</code>: Date and time when ticket claiming opens</p>
</li>
</ul>
<p>If the input is valid, the event is inserted into the MySQL <code inline="">events</code> table.</p>
<hr>
<h3>2. <strong>Get All Events</strong></h3>
<p><strong>Endpoint</strong>: <code inline="">GET /api/getEvents</code></p>
<p>Fetches all existing events from the database. Each event object returned includes:</p>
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
<p><code inline="">eventID</code>: ID of the event</p>
</li>
<li>
<p><code inline="">netID</code>: User’s university identifier</p>
</li>
</ul>
<p>The server checks if the event exists, whether tickets are available, and whether the user has already claimed a ticket for this event. If valid, it:</p>
<ul>
<li>
<p>Stores the ticket on the blockchain</p>
</li>
<li>
<p>Decreases the <code inline="">totalTickets</code> in the database</p>
</li>
</ul>
<p>Duplicate ticket claims are rejected.</p>
<hr>
<h3>4. <strong>View Wallet (Tickets)</strong></h3>
<p><strong>Endpoint</strong>: <code inline="">GET /getWallet</code></p>
<p>Retrieves a list of all <strong>unvalidated</strong> tickets that the user owns. Each ticket returned includes:</p>
<ul>
<li>
<p>Event title</p>
</li>
<li>
<p>Event date</p>
</li>
<li>
<p>A QR code string containing ticket ID and hashed NetID</p>
</li>
</ul>
<p>This is displayed on the frontend "Wallet" page.</p>
<hr>
<h3>5. <strong>Unclaim a Ticket</strong></h3>
<p><strong>Endpoint</strong>: <code inline="">POST /unclaimticket</code></p>
<p>Reverses a ticket claim if the user decides not to attend. Requires:</p>
<ul>
<li>
<p><code inline="">eventID</code></p>
</li>
<li>
<p><code inline="">netID</code></p>
</li>
</ul>
<p>The ticket is deleted from the blockchain and the available tickets are incremented in the database.</p>
<hr>
<h3>6. <strong>Verify a Ticket</strong></h3>
<p><strong>Endpoint</strong>: <code inline="">POST /verifyticket</code></p>
<p>Used by event staff to validate a ticket during scanning. Once verified:</p>
<ul>
<li>
<p>The blockchain marks the ticket as validated</p>
</li>
<li>
<p>The user gains 1 point in the <code inline="">users</code> table</p>
</li>
</ul>
<hr>
<h3>7. <strong>Penalize Unverified Tickets</strong></h3>
<p><strong>Endpoint</strong>: <code inline="">POST /penalizeunverified</code></p>
<p>This background task runs after an event:</p>
<ul>
<li>
<p>Checks all tickets for the event</p>
</li>
<li>
<p>Deducts 1 point if the ticket was not validated</p>
</li>
<li>
<p>Ensures that user points cannot drop below 0</p>
</li>
</ul>
<p>This encourages attendance by penalizing no-shows.</p>
<hr>
<h2>Important Backend Functions</h2>
<ul>
<li>
<p><strong><code inline="">toBytes16(str)</code></strong>: Converts a string (like seat designation) into a 16-byte buffer for blockchain storage.</p>
</li>
<li>
<p><strong><code inline="">callWithFailover()</code></strong>: Communicates with blockchain smart contracts and retries with backup nodes on failure.</p>
</li>
<li>
<p><strong><code inline="">Web3.utils.keccak256()</code></strong>: Hashes NetIDs before interacting with blockchain to ensure user privacy.</p>
</li>
</ul>
<hr>
<h2>Frontend Overview (Vue.js)</h2>
<p>The frontend consists of Vue 3 components that interact with the backend and provide a smooth user experience for event management and ticket handling.</p>
<hr>
<h3><code inline="">events.vue</code></h3>
<p>Displays a list of upcoming events and allows users to claim tickets.</p>
<p><strong>Important Features:</strong></p>
<ul>
<li>
<p><code inline="">fetchEvents()</code>: Fetches all available events from <code inline="">/api/getEvents</code>.</p>
</li>
<li>
<p><code inline="">claimTicket(eventID)</code>: Claims a ticket by sending a <code inline="">POST</code> request to <code inline="">/claimticket</code>.</p>
</li>
<li>
<p><code inline="">validateEvent()</code>: Validates event input before allowing event creation.</p>
</li>
<li>
<p><code inline="">addEvent()</code>: Sends a <code inline="">POST</code> request to <code inline="">/addevent</code> to add a new event.</p>
</li>
<li>
<p><code inline="">toggleSport(sport)</code>: Enables filtering by sports categories.</p>
</li>
<li>
<p>Displays ticket opening times and total ticket availability for each event.</p>
</li>
</ul>
<hr>
<h3><code inline="">wallet.vue</code></h3>
<p>Displays all tickets a user owns and provides an option to unclaim them.</p>
<p><strong>Important Features:</strong></p>
<ul>
<li>
<p><code inline="">fetchTickets()</code>:</p>
<ul>
<li>
<p>Retrieves the user's NetID.</p>
</li>
<li>
<p>Fetches all unvalidated tickets by sending a <code inline="">GET</code> request to <code inline="">/getWallet</code>.</p>
</li>
</ul>
</li>
<li>
<p><code inline="">unclaimTicket(eventID)</code>:</p>
<ul>
<li>
<p>Sends a <code inline="">POST</code> request to <code inline="">/unclaimticket</code>.</p>
</li>
<li>
<p>Increments the number of available tickets back into the event.</p>
</li>
</ul>
</li>
<li>
<p><strong>QR Code Download</strong>:</p>
<ul>
<li>
<p>Users can download a QR code image linked to each ticket.</p>
</li>
</ul>
</li>
</ul>
<p>Tickets are sorted by event date and styled for easy readability.</p>
<hr>
<h3><code inline="">verify.vue</code></h3>
<p>Primarily used by event staff to verify tickets at event entry points.</p>
<p><strong>Important Features:</strong></p>
<ul>
<li>
<p><code inline="">handleSubmit(event)</code>:</p>
<ul>
<li>
<p>Parses the input QR code (format: <code inline="">eventID$$$hashedNetID</code>).</p>
</li>
<li>
<p>Fetches the staff's NetID.</p>
</li>
<li>
<p>Sends a <code inline="">POST</code> request to <code inline="">/verifyticket</code> to validate the ticket and award points.</p>
</li>
</ul>
</li>
<li>
<p><strong>Text Input and File Upload</strong>:</p>
<ul>
<li>
<p>Supports manual text input for ticket codes.</p>
</li>
<li>
<p>Upload field is present but not implemented yet.</p>
</li>
</ul>
</li>
<li>
<p><code inline="">closePopup()</code>:</p>
<ul>
<li>
<p>Closes a success popup after a ticket is verified.</p>
</li>
</ul>
</li>
<li>
<p>Clear error handling and user-friendly alerts.</p>
</li>
</ul>
<hr>
<h2>🔒 Security</h2>
<ul>
<li>
<p><strong>NetIDs are hashed</strong> before being sent to or stored on the blockchain to protect user identities.</p>
</li>
<li>
<p><strong>Parameterized SQL queries</strong> are used to prevent SQL injection attacks.</p>
</li>
<li>
<p><strong>CORS restrictions</strong> allow only requests from <code inline="">localhost:8082</code>, blocking other unauthorized sources.</p>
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
<p>This system provides an efficient, blockchain-backed way to manage event ticketing. It integrates:</p>
<ul>
<li>
<p><strong>Relational databases</strong> (for event and user information)</p>
</li>
<li>
<p><strong>Blockchain smart contracts</strong> (for secure, tamper-proof ticket ownership)</p>
</li>
<li>
<p><strong>Vue.js frontend</strong> (for an intuitive user experience)</p>
</li>
</ul>
<p>Tickets are easy to claim, verify, and track, while the point system rewards active participation.</p>
<hr>
</body></html><!--EndFragment-->
</body>
</html>