## Problem Statement / Background

### University of Connecticut Background
The University of Connecticut (UCONN) is a Division I athletic institution, recognized as one of the "best colleges for sports." With a history of highly competitive teams, including recent back-to-back Men's Basketball national titles, the demand for tickets to UCONN games has surged. Unfortunately, this increased demand has led to some students reselling their tickets at exorbitant prices, creating a black market that exploits fellow students and loyal fans. This reselling hurts the passion and fairness of the events. This project aims to address this issue by implementing a secure, blockchain-based ticketing system that ensures fair access to UConn athletic events for all students.

### Project Background
The University of Connecticut's recent athletic successes have made student tickets increasingly difficult to obtain, leading to a black market of ticket resales for profit. This project aims to develop a blockchain system that links each student ticket to the purchaser's PeopleSoft ID, requiring both the ticket and ID for entry. Only administrators would have the authority to transfer tickets, effectively eliminating the black-market resale of student tickets.

## Objectives
The primary goals of this project are:
- **Creation of a Cloud-Based Application**: Develop a cloud-based application capable of generating secure mock student tickets for potential implementation into the University of Connecticut's student ticketing software.
- **Functional Vue.js Application**: Create a functional Vue.js application with forms to generate secure tickets on the blockchain and transfer those secure tickets.
- **Hosting on Google Cloud**: Host the application on Google Cloud, ensuring all code is housed or stateless in Google Cloud.

### Secondary Goals
- **Learning and Experience**: Gain valuable experience and knowledge in blockchain technology, cloud computing, and web development.
- **User Feedback**: Collect feedback from potential users to improve the system.
- **Scalability**: Ensure the system can be scaled to handle increased demand in the future.
- **Benefit to UConn**: Provide a solution that benefits the university community.
- **Career Help**: Enhance the career prospects of team members through practical experience.

## Scope
### Included
- Development of a Vue.js application for ticket generation and transfer.
- Integration with a blockchain network for secure ticket management.
- Hosting the application on Google Cloud.
- Ensuring the application is stateless and scalable.

### Excluded
- Full integration with the existing UConn ticketing system (this project focuses on a mock implementation).
- Development of a mobile application (future expansion possibility).
- Advanced security features beyond basic blockchain security.

## Audience
- **Primary Users**: UConn students who will use the system to obtain and transfer tickets.
- **Secondary Users**: UConn administrators who will manage the ticketing system.
- **Stakeholders**: UConn athletic department, IT services, and the broader university community.

## Technologies Used
- **Frontend**: Vue.js for building the user interface.
- **Backend**: Express.js for server-side logic.
- **Blockchain**: Ethereum or Hyperledger Fabric for secure ticket management.
- **Hosting**: Google Cloud for deploying and hosting the application.
- **Database**: MongoDB or PostgreSQL for storing non-sensitive ticketing data.

## Security
Security is crucial for our project because it ensures that the system isn't compromised by unauthorized users or exploited to create fraudulent tickets. By preventing fraud, the system maintains trust with both the university and the students, ensuring that only eligible students receive valid tickets. With a blockchain solution, the immutability of the ledger and cryptographic verification provide strong defenses against tampering and ticket duplication. However, security isn't the biggest factor for a few reasons:

1. **Free Tickets**: Since the tickets are distributed for free, the financial incentive for attacks (e.g., forging tickets for profit) is much lower compared to systems where tickets are sold at high value. This reduces the likelihood of sophisticated hacking attempts aimed at bypassing security.
2. **User Experience**: Given that our system will be used by students, it's essential to prioritize ease of use and accessibility. If the system is overly complex or difficult to use in the name of security, it could discourage students from engaging with it or create unnecessary friction during high-demand periods like game days.

Security is still relatively high priority in the decision matrix as it is always important, however the reasons above express why it isn't our top priority.

## Support for Blockchain Frameworks
It’s important for some existing support for blockchain networks to be integrated into our backend just because nobody on our group has significant experience in creating a blockchain network, so existing support would be very beneficial. However, our goal with this project is to learn the technology, so we still will want to do the bulk of the work when creating our network. This is why support for blockchain networks is not weighted very high.

## Performance/Scalability
Around 1/5 of seats in Gampel are reserved for students, there are ~10,000 seats so roughly 2,500 are for students, meaning there should be around 2,500 tickets per game. Let’s assume that everyone transfers their ticket one time after claiming it initially, that means there are 5,000 ticket transactions per game (definitely an overestimate). During peak basketball season, the men’s and women’s teams have around 2.5 home games per week combined, 5000 * 2.5 = 12,500 transactions per week on average during the height of the basketball season.

Blockchain capabilities are usually measured in transactions per second. Converting 12,500 transactions per week into transactions per second gives 0.02 transactions per second. A network like Ethereum (which we are planning on using) can handle 30 transactions per second. This is all to say that performance shouldn’t be a huge concern here because our problem requires a very small bandwidth of transactions compared to what these cloud networks and blockchain networks are capable of. For this reason, performance/scalability is weighted relatively low.

## Ease of Use
Ease of use is important to any project. However, in this case, any challenges we run into with the backend will be able to be treated as a learning experience. It is important that we are able to understand the technology we are using. For this reason, ease of use is relatively low, while still being a factor.