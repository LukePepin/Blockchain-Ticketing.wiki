### Introduction
As our senior capstone project for the Blockchain Ticketing system progresses, development will continue until May 2025. As of December 2024, the project is still ongoing, with several improvements and additions needed to meet our initial goals and aspirations. This section outlines the future plans and development goals for the project.

### Security Plans
Currently, the project's MVP places network security in low regard. While the project aims to significantly improve ticketing and event security for UConn, the application is currently vulnerable to several security threats:

- **XSS Exploits**: No sanitization methods are employed on the forms within the website, opening avenues for attackers to inject malicious scripts. Future work will focus on implementing robust input validation and sanitization techniques to prevent such exploits.
- **Cookie Theft**: The authentication cookie obtained after the UCONN CAS process lacks security attributes, making it susceptible to theft. Future enhancements will include setting security attributes such as `HTTPOnly`, `SameSite`, `Secure`, and defining `Max-Age/Expiry` to protect against various attack vectors.

### UI Plans
The current user interface and experience do not meet the standards expected of an application in 2025. Initial development has prioritized transparency and minimized frontend code to facilitate seamless backend integration. Future UI improvements will include:

- **Adopting UConn's Style**: Emulating the HTML and CSS styles of the current UConn student ticketing system to align with university standards.
- **Accessibility Features**: Adding options for light/dark mode, colorblind accessibility, and language preferences to enhance user experience.
- **Responsive Design**: Ensuring the application is fully responsive and mobile-friendly, with additional improvements to the existing media queries.

### Mobile Applications
Given that the majority of university students access their tickets on mobile devices, it is crucial for our application to be mobile-friendly. Significant steps have already been taken to ensure this, as seen in the following snippet from `/vue-app/src/components/Header.vue`:

```css
/* Media query for mobile devices */
@media (max-width: 768px) {
    header {
        flex-direction: column;
        /* Stack items vertically */
        height: auto;
        /* Adjust height for vertical layout */
    }

    .logo {
        margin-right: 0;
        margin-bottom: 1rem;
        /* Add space below the logo */
    }

    .title-wrapper {
        justify-content: center;
    }

    h1 {
        font-size: 1.2rem;
        /* Adjust font size for smaller screens */
    }
}
```

This code snippet ensures that the header and other elements adjust appropriately for mobile devices, enhancing the user experience on smaller screens. Future improvements will build upon this foundation to ensure the application is accessible and user-friendly across all devices, such as:

- **Optimized Mobile UI**: Further refining the mobile user interface to ensure ease of use and accessibility.
- **Native Mobile Apps**: Exploring the development of native mobile applications for iOS and Android to provide a seamless user experience.

### Ticket Display and EventID
One of the major future challenges is improving the ease of use and functionality of displaying tickets within the blockchain wallet and linking them to the user's NetID. Future work will focus on:

- **Event Database**: Creating a comprehensive database of events to display relevant information for each ticket.
- **Enhanced Data Flow**: Ensuring a constant and efficient flow of information between the frontend and backend to provide real-time updates and a seamless user experience.

### Conclusion
The future work outlined above aims to address the current limitations and enhance the overall functionality, security, and user experience of the Blockchain Ticketing system. By focusing on these areas, we aim to deliver a robust and user-friendly application that meets the needs of UConn students and administrators.