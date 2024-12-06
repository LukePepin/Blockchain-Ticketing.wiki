# Privacy and Confidentiality in Blockchain-Based Ticketing Systems
***Makenzie Jones - Senior Design CSE Team 45***


## Introduction

Privacy and confidentiality are essential considerations in the design of our blockchain-based ticketing system for UConn athletic events. While blockchain technology emphasizes transparency, safeguarding sensitive information such as student data requires balancing openness and security. This paper explores the protection of student information while maintaining system transparency and accessibility, focusing on an implementation using Ethereum smart contracts and off-chain storage. The system must ensure privacy and security without compromising functionality, particularly given the importance of protecting student data.

## Data Privacy Challenges

Blockchain’s decentralized nature introduces both advantages and challenges for data privacy. While transparency and immutability are core features of blockchain, they can conflict with privacy regulations like the Family Educational Rights and Privacy Act (FERPA) and the General Data Protection Regulation (GDPR). For instance, the GDPR introduces stringent requirements around data ownership, control, and the right to be forgotten, all of which pose difficulties in blockchain's immutable architecture. This introduces difficulties in ensuring compliance when data is stored on an immutable blockchain, as traditional data removal processes (e.g., the right to be forgotten) are nearly impossible to implement without violating the core characteristics of blockchain (CNIL 2018). This immutability raises concerns about how personal data, once stored, can ever be adequately controlled by its owner.

Additionally, blockchain’s transparency can inadvertently expose transaction patterns or personal data, which poses privacy risks. The challenge is especially pressing when sensitive information such as student identities and interactions with the system are at stake. And again, in educational settings the need to protect this type of private student data is heightened, as it is essential to adhere to the regulations mentioned. Failure to comply with such privacy laws can result in severe legal and reputational consequences for educational institutions (CoinGeek).

### Real-World Application of GDPR Compliance

A real-world example of these challenges comes from the decentralized identity management system in Estonia, which utilizes blockchain technology to manage citizen data. While Estonia's blockchain-based system is known and respected for its efficiency and security, the country had to address compliance with the European Union’s GDPR by implementing measures that allow data controllers to maintain oversight and privacy while using the system (Financial Crime Academy 2024).

### Our Solution
Even though blockchain technology presents challenges in the security sense, it's important to note that at the same time it can provide privacy-enhancing advantages. Permissioned blockchains, for example, restrict access to specific participants which can increase control over who can view and validate transactions (CoinGeek). However, there are limitations in balancing these capabilities while adhering to broader legal and regulatory requirements. While the UConn blockchain ticketing system must enable efficient ticket distribution and verification, privacy must be carefully maintained to ensure students' sensitive data remains protected.

By leveraging private and permissioned blockchain technologies, our system strikes a balance between transparency and confidentiality. Private blockchains allow greater control over who can participate in the network, thereby reducing the risk of unauthorized access to personal data. These systems can also enforce access controls and revocation of permissions more easily than public blockchains (CNIL 2018).

Additionally, incorporating strong encryption mechanisms and reducing the amount of personal data stored on-chain are two of our practical strategies for achieving compliance with regulations like GDPR. For instance, by storing only one hashed identifier on-chain and keeping personal data off-chain, the system allows for improved data privacy without sacrificing the benefits of blockchain’s transparency (Chen 2024).

## Student Data Structure

Our system adheres to privacy-preserving principles, ensuring minimal on-chain storage. This aligns with the concept of "data minimization" under the GDPR, which requires data controllers to limit the collection of personal data to what is strictly necessary for the purpose (CNIL 2018). By employing these principles, the system reduces the risk of exposure of sensitive student information.

### Hashing on the Blockchain

In our blockchain-based system, key student data elements are hashed to maintain confidentiality while still allowing verification processes to occur. For example, a smart contract may contain the following elements:

- **NetID (hashed)**: By hashing the student's NetID (which is public information to begin with), we prevent the exposure of personal information such as transaction patterns and more, keeping that information confidential even on a public blockchain.
- **Ticket Status (non-sensitive)**: Information about ticket validity is stored directly, as it does not compromise student privacy. The same is true for the below smart contract elements.
- **Ticket ID**
- **Event ID**
- **Timestamp**

This approach of hashing and minimizing student identifiers on the blockchain ensures the system remains compliant with privacy regulations while functioning effectively in a decentralized environment (ETH Zürich).

## Off-Chain Storage

To additionally address privacy concerns, our system utilizes off-chain storage for sensitive data. On-chain data is limited to non-identifiable information, while personal data is stored securely off-chain using encryption techniques, thus enhancing security (Chen 2024). Student NetIDs can be used to map a smart contract to their personal information in the back end, and that structure in the hashed database may look like the following:

- **NetID**
- **Full Name**
- **PeopleSoft ID**
- **UConn Email**
- **Student Status**
- **Transaction History**

This hybrid model allows us to balance the transparency and efficiency offered by blockchain with the need to protect sensitive data. Off-chain storage, often secured with encrypted databases as in our case, also provides more flexibility when dealing with privacy rights, such as the right to erasure under GDPR (CoinGeek 2024).

## Security Measures

Currently in terms of security, our system includes smart contracts that are carefully audited to prevent common security vulnerabilities, such as reentrancy attacks, that could compromise the system (Financial Crime Academy 2024). Also, our system implements encryption for necessary on- and off-chain data storage, ensuring that even in the event of a breach, student data remains protected. This multi-layered approach to security ensures both data integrity and privacy.

### Use of Zero-Knowledge Proofs

Another emerging solution to blockchain’s privacy challenges is the use of zero-knowledge proofs (ZKPs). ZKPs enable one party to prove to another that they know a value (e.g., a valid ticket) without revealing the value itself. Integrating ZKPs into our ticketing system could significantly enhance privacy. For instance, students would be able to verify ticket ownership without revealing any personal details, adding an extra layer of protection to their data (Bonneau et al., 2016).

### Future Considerations

As the system evolves, we may plan to employ comprehensive security measures including automated testing, penetration testing, and continuous security monitoring, ensuring that potential vulnerabilities are quickly identified and addressed. Similarly, layer-2 scaling solutions, such as rollups, could be considered to improve the system's efficiency and scalability, allowing us to accommodate growing user demand while maintaining privacy (Bonneau et al., 2016). We could also integrate advanced analytics capabilities to provide valuable insights while continuing to respect student privacy through anonymized data analysis.

## Conclusion

Our blockchain-based ticketing system successfully balances the need for transparent ticket distribution with strong privacy protection. Through careful implementation of smart contract architecture, off-chain storage solutions, and advanced encryption techniques, we can maintain student privacy while ensuring system integrity and functionality. The multi-layered approach to security and privacy, combined with our commitment to regulatory compliance and user rights, creates a secure and trustworthy platform for UConn athletic event ticketing.

## Works Cited

1. Chen, R. (2024, September 23). *Decoding Blockchain Privacy for EVM: An Overview of the Evolving Landscape*. Kaleido. [Link.](https://www.kaleido.io/blockchain-blog/blockchain-privacy-for-evm#:~:text=Split%20On%2DChain/Off%2DChain%20Toolkits&text=This%20model%20is%20designed%20to,outputs%20on%20Ethereum%2Dbased%20networks)
2. CoinGeek. (n.d.). *Blockchain and Data Privacy in the Web3 Era: How to Secure and Protect Your Data*. CoinGeek. [Link.](https://coingeek.com/blockchain101/blockchain-and-data-privacy-in-the-web3-era-how-to-secure-and-protect-your-data/#:~:text=Private%20and%20permissioned%20blockchains,decentralized%20than%20their%20private%20counterparts)
3. Commission Nationale de l’Informatique et des Libertés. (2018, October 29). *Blockchain and the GDPR: Solutions for a responsible use of the blockchain in the context of personal data*. CNIL. [Link.](https://www.cnil.fr/en/blockchain-and-gdpr-solutions-responsible-use-blockchain-context-personal-data#:~:text=In%20practice%2C%20there%20are%20several,merely%20%E2%80%9Ctraditional%E2%80%9D%20distributed%20databases)
4. Eidgenössische Technische Hochschule Zürich. (n.d.). Security and Privacy of Blockchains. ETH Zürich. [Link.](https://syssec.ethz.ch/research/Blockchain.html)
5. Financial Crime Academy. (2024, September 5). *Blockchain and Privacy: Navigating the Balance between Transparency and Data Protection*. Financial Crime Academy. [Link.](https://financialcrimeacademy.org/blockchain-and-privacy/#:~:text=Each%20transaction%20on%20a%20blockchain,both%20transparent%20and%20privacy%2Dpreserving)
6. Bonneau, J., Felten, E., Goldfeder, S., Miller, A., & Narayanan, A. (2016, July 19). *Bitcoin and Cryptocurrency Technologies: A Comprehensive Introduction*. Princeton University Press.