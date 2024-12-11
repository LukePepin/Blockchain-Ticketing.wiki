### Introduction
The frontend of the Blockchain Ticketing project is built using **Vue.js** and is served by an **Express** server on **Google Cloud**. This setup ensures a responsive and dynamic user interface, coupled with robust backend support.

### Key Features
- **Authentication**: Utilizes NodeJS with packages like Express, Axios, and Cookie-Parser to handle user login and session management.
- **Dynamic Ticket Management**: Allows users to request, transfer, and validate tickets seamlessly.
- **Real-time Updates**: Ensures users have the latest information on ticket availability and event details.

### Project Structure
```
/vue-app
  /dist
    /assets
    favicon.ico
    index.html
    uconn_huskies-logo.ico
  /public
    favicon.ico
    uconn_huskies-logo.ico
  /src
    /assets
    /components
      /icons
      GenerateTicket.vue
      Header.vue
      TransferTicket.vue
      NotFound.vue
    App.vue
    main.js
    router.js
  package.json
  vite.config.js
```

### Frontend-Backend Interaction

#### Overview
The frontend views, built using Vue.js and served by an Express server, communicate with the backend through API endpoints defined in the Express server. These endpoints handle requests for generating and transferring tickets.

#### Authentication System
The login process uses the UConn CAS (Central Authentication Service). When a user clicks the login button, they are redirected to the CAS login page. Upon successful authentication, CAS redirects back to the `/login/callback` endpoint with a ticket, which is then validated by the backend. If valid, the user's NetID is stored in a cookie.

**API Endpoints for Authentication**:
- `/login`: Redirects to CAS for authentication.
- `/login/callback`: Handles the CAS response and validates the ticket.
- `/logout`: Logs out the user and clears the NetID cookie.

#### Ticket Generation
The ticket generation view sends data to the backend via a POST request to the `/api/generate-ticket` endpoint. The request includes the user's NetID, Event ID, and optional Seat ID.

**API Endpoint for Ticket Generation**:
- `/api/generate-ticket`: Generates a ticket based on the provided NetID, Event ID, and Seat ID.

**Handling the Response**:
```javascript
const submitForm = async () => {
    const response = await axios.post('/api/generate-ticket', {
        netID: netid.value,
        eventID: eventid.value,
        seatInfo: seatid.value
    });
    notificationMessage.value = "Transaction processing check back in a few minutes";
    showModal.value = true;
};
```

#### Ticket Transfer
The ticket transfer view interacts with the backend by sending a POST request to the `/api/transfer-ticket` endpoint with the sender's NetID, receiver's NetID, and Event ID.

**API Endpoint for Ticket Transfer**:
- `/api/transfer-ticket`: Transfers a ticket from one NetID to another.

**Handling the Response**:
```javascript
const submitForm = async () => {
    const response = await axios.post('/api/transfer-ticket', {
        SendernetID: senderNetID.value,
        eventID: eventID.value,
        ReceiverNetID: receiverNetID.value
    });
    notificationMessage.value = "Ticket transferred successfully";
    showModal.value = true;
};
```

### Error Handling
Errors from the backend are caught and appropriate messages are displayed to the user, through modals.

### Security Considerations
Data is protected using HTTPS for secure communication, and sensitive information like user credentials is hashed before being sent. User credentials are hashed using Web3's keccak256 function before being processed.

### Code Snippets and Examples
**Example of an API call from the frontend to the backend**:
```javascript
const response = await axios.post('/api/generate-ticket', {
    netID: netid.value,
    eventID: eventid.value,
    seatInfo: seatid.value
});
```

**Processing and displaying the response in the frontend**:
```javascript
const submitForm = async () => {
    const response = await axios.post('/api/generate-ticket', {
        netID: netid.value,
        eventID: eventid.value,
        seatInfo: seatid.value
    });
    notificationMessage.value = "Transaction processing check back in a few minutes";
    showModal.value = true;
};
```

### Conclusion
Vue.js and NodeJS work together to create a seamless user experience, with NPM managing dependencies and packages. This integration allows for efficient development and a robust, scalable application.