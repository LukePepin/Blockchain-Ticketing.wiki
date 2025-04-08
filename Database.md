<html>
<body>
<!--StartFragment--><html><head></head><body><p>Absolutely — thanks for clarifying!<br>
Here’s a much <strong>more detailed</strong> (and <strong>text-only</strong>) version of your <strong>GitHub Wiki page</strong>, around 700 words like you asked — full of proper explanations.</p>
<hr>
<h1>📚 Ticketing System: Backend and Frontend Documentation</h1>
<p>This documentation provides a complete guide to the backend and frontend structure of the Ticketing System project. It explains the server setup, database interactions, blockchain communication, and user interface behavior.</p>
<hr>
<h2>⚙️ Server Overview</h2>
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
npm run dev
# or
node backendserver.js
</code></pre>
<p>Environment variables like <code inline="">DB_HOST</code>, <code inline="">DB_USER</code>, <code inline="">DB_PASSWORD</code>, and <code inline="">DB_NAME</code> must be set in a <code inline="">.env</code> file.</p>
<hr>
<h2>🗺️ API Endpoints</h2>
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
<p>When ticket sales open</p>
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
<p>Decreases the <code inline="">totalTickets</code> count in the database.</p>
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
<p>It deletes the ticket from the blockchain and increments the total available tickets in the database.</p>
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
<h2>🔐 Important Backend Functions</h2>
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
<h2>🖥️ Frontend Overview (Vue.js)</h2>
<p>The frontend consists of Vue 3 components that interact with the backend APIs. It primarily includes:</p>
<hr>
<h3><code inline="">events.vue</code></h3>
<ul>
<li>
<p>Displays a list of <strong>upcoming events</strong>.</p>
</li>
<li>
<p>Filters events by <strong>sport</strong> (e.g., Basketball, Football, Hockey, Soccer).</p>
</li>
<li>
<p>Lets users <strong>claim tickets</strong>.</p>
</li>
<li>
<p>Provides an <strong>admin popup</strong> for adding new events.</p>
</li>
</ul>
<p><strong>Important Features:</strong></p>
<ul>
<li>
<p><code inline="">fetchEvents()</code>: Loads all events from <code inline="">/api/getEvents</code>.</p>
</li>
<li>
<p><code inline="">claimTicket(eventID)</code>: Claims a ticket by calling <code inline="">/claimticket</code>.</p>
</li>
<li>
<p><code inline="">addEvent()</code>: Admins can add new events with full validation (e.g., no past dates allowed).</p>
</li>
</ul>
<p>The events are filtered and sorted by their ticket open times.</p>
<hr>
<h3><code inline="">wallet.vue</code></h3>
<p>(Not provided, but based on system behavior.)</p>
<ul>
<li>
<p>Shows all tickets currently owned by the user.</p>
</li>
<li>
<p>Displays QR codes for event entry.</p>
</li>
<li>
<p>Only non-validated (unused) tickets are shown.</p>
</li>
</ul>
<hr>
<h3><code inline="">verify.vue</code></h3>
<p>(Not provided, but based on system behavior.)</p>
<ul>
<li>
<p>Used by event administrators.</p>
</li>
<li>
<p>Scans QR codes.</p>
</li>
<li>
<p>Calls <code inline="">/verifyticket</code> to validate tickets and reward users with points.</p>
</li>
</ul>
<hr>
<h2>🔒 Security</h2>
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
<h2>🗃️ System Dependencies</h2>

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
<h2>📄 Conclusion</h2>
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