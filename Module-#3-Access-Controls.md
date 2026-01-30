# Module #3: 'Access Controls'
Lecture Slides: [Link](https://docs.google.com/presentation/d/17TmLsijrlSroSiaplROdvxcKoJHYl3x7g4xwv_mDoyk/edit?slide=id.g3b83885f60f_0_12#slide=id.g3b83885f60f_0_12)
Date: 1/30



## Vocab --
### Access Control examples
- entering a data center using a key, code, or bioauth
- prompt user for username and passwords
- denying access
### methods for protecting data integrity
- Checksums or hashes are the results of a hashing algorithm being used
- If a hash of a file being transmitted is the same on the origin and destination, then the file hasn’t been modified in transit.
- Hashes like MD5 and SHA1 are often available to users to check that a download was successful 
- You can also set alerts on files using monitoring software
- Encryption can be used to prevent people from accessing files and therefore modifying them
### different items to AC
- Network Access: Must be restricted, protected, and monitored
- System Access: Servers, printers, or any other shared device on the network
- Data Access: Accessing and modifying files, documents, and databases
- Data should be restricted, protected, and monitored
### Administrative AC
- Main driver for AC in the organization
- Ensured through policies and procedures
- Requires an appropriate and accurate description of roles and responsibilities
- Separation of duties is necessary
- Various AC strategies support this
### Access Rights
- Certain info must be read-only, so it can be seen but not changed
- Some people may need the ability to change or modify content
- Others may need to create new files or delete current ones
- Individual and group policies can be used
### Technical Controls
- Passwords, Smart Cards, Encryption, Network Access, Routers, Switches, and Cables
- System Access: Operating Systems, Applications, Services, Data
### AC
- DAC: Discretionary Access Control - “You specifically”
- MAC: Mandatory Access Control - “Government said so”
- RBAC: Role Based Access Control - “All of these jobs”
- ABAC: Attribute-Based Access Control - “Anyone doing this.”
### AC Implementation
- Access Control List (ACL)
- Determines which users and process are allowed access
- File System Permissions operate as an ACL
- **R**ead, **W**rite, modify/e**X**ecute
### Network ACL
- Acts as a network filter to filter out undesired traffic
- Not as sophisticated as a firewall or other network security devices
- As simple as permitting or denying hosts inside the organizational network
- Normally configured on routers or switches
- When network packet arrives, router checks the ACL
- ACL is implemented at the network layer of the TCP/IP
### AAA
- Framework for controlling access to computer resources, enforcing policies, auditing usage, and providing the information necessary to bill for services
- Authentication: Process of verifying users by their profile: Name, Passwords, Phone numbers, Digital signatures and certificates
- Authorization: proccess of enforcing policies and access: Time restrictions, Resource access, Restrictions, Multiple or single access
- Accounting: measures resources users consume: Amount of system time
Amount of data sent/received, Logged usage info, Uses protocols like RADIUS, TACACS+, and Kerberos*
### Identity and Access Management (IDAM)
- IDAM is a framework containing processes, technologies and policies for managing digital identities & providing authentication and authorization controls ensuring data integrity
- Enabling single ID across organizations & networks
- Helps protect resources from unauthorized access & comply with security regulations
- Comprised of People, Processes & Tech to manage user ID & access
- Provides correct info to the right user at the right time



## Main Ideas --
- idea

## Useful Commands --

### Visuals -- 

