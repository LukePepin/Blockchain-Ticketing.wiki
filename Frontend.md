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
    App.vue
    main.js
    router.js
  package.json
  vite.config.js
```

### Header Component
The header component includes the UConn Huskies logo, the project title, and a login button. The login button redirects users to the authentication page.

### Ticket Generation View
This view allows users to generate tickets by entering their NetID, Event ID, and optionally a Seat ID. It includes a form for input and a button to submit the ticket generation request. There is also a button to navigate to the ticket transfer view.

### Ticket Transfer View
This view enables users to transfer tickets by entering their current NetID and the new NetID to which the ticket should be transferred. It includes a form for input and a button to submit the transfer request. There is also a button to navigate back to the ticket generation view.

### Conclusion
Vue.js and NodeJS work together to create a seamless user experience, with NPM managing dependencies and packages. This integration allows for efficient development and a robust, scalable application.