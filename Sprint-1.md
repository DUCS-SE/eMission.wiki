## Sprint Inception

### Sprint Planning Poker
    TOTAL STORY POINTS: 42


1a. As an eMission User, I want to input my mileage before and after a drive, so I can receive an accurate calculation for my carbon emissions for the drive. MVP- addresses highest risk and is the main goal of the application 

    21 story points 

    Make a prototype with Figma for the calculation screen 

    Design a UI for the calculation screen 

    Find an API for calculation 

    Learn how to use the API and test it with Postman 

    Test some values once the API is working 

    Display the carbon footprint data to the user


1b. As an eMission User, I want to receive an accurate carbon emission footprint calculation, so that I know how much carbon my unique driving habits are creating. MVP 

    8 story points 

    Learn what a carbon footprint calculation looks like (units measured, etc.) 

    Making sure the calculations are accurate 

    Display the carbon footprint data to the user 

    Creating a response such as “Based on your mileage, your carbon footprint for the day based on driving (their car name) for (miles) is ( ).”


1c. As an eMission User, I want to log into my account, so that I can access the app. Stretch for Sprint 1, begin starting on this. 
        
     13 story points (lower priority for this sprint) 

     Create a UI for logging in 

     Create a UI for signing up 

     Decide 2-Factor authentication method (if any) 

     Verify user info and authorize user identity 

     Handle errors

---
### Attack Patterns & Risks


Phishing Attacks

User's data could be at risk from a phishing attempt. If they click on a link that supposedly lets them join a eMission club or challenge, their login information could be stolen. If this attack is successful, it could lead to identy theft and financial loss for our legitimate users. To prevent this, application needs to prevent fradulent websites from opening. 

Ref: https://www.phishing.org/what-is-phishing

---

SQL Injection

Hostile data is sent to an interpreter as part of a command or a query. Attacks
can be launched against SQL, XML, OS commands, SMTP Headers, NoSQL,
and program arguments, to name a few.

Ref: https://owasp.org/Top10/A03_2021-Injection/

---

DoS Attack

A denial of service attempt caused from several requests to the site. This will make our site unavailable for our users. If our system architecture cannot meet the traffic demands of our application, the system will be at a greater risk for a Denial of Service 

Ref: https://owasp.org/www-community/attacks/Denial_of_Service

---

Identification & Authorization Failures

Our site may be at risks of authentification failures. This can occur if the application permits automated attacks such as credential stuffing, where the attacker has a list of valid usernames and passwords. Attackers can also brute force an automated attack. Also if our passwords are weakly hashed or encrypted. 

Ref: https://owasp.org/Top10/A07_2021-Identification_and_Authentication_Failures/

---

Exploit a Security Misconfiguration

Either an anonymous external attacker or an authorized user exploits a
security misconfiguration at the platform, web server, application server,
database, or framework level. Misconfigurations include missing patches, use
of default accounts, unnecessary services, proper permissions, etc

Ref: https://owasp.org/Top10/A05_2021-Security_Misconfiguration/

---

Cryptographic Failures

These failures can occur if the data being sent within our application is poorly encrypted or just in plain text. The user's personal information (passwords, locations, etc), could all be at risk of a cryptographic failure.  

Ref: https://owasp.org/Top10/A02_2021-Cryptographic_Failures/

---
Insecure Design

Insecure design is a broad category representing different weaknesses, expressed as “missing or ineffective control design.”. We differentiate between design flaws and implementation defects for a reason, they have different root causes and remediation. A secure design can still have implementation defects leading to vulnerabilities that may be exploited. One of the factors that contribute to insecure design is the lack of business risk profiling inherent in the software or system being developed, and thus the failure to determine what level of security design is required. This can be avoided by limiting resource consumption by user or service, and by writing unit and integration tests to ensure resistance to the threat model.

Ref: https://owasp.org/Top10/A04_2021-Insecure_Design/

---
### Abuse Cases

| **Abuse Case** | **Description** | 
|:---------|:--------|
|Phishing Attack | As a phishing attacker, I want to send users a fake email to join a club, so that I can redirect them to a fake eMission website to steal data. |
| SQL Injection| As a SQL injector, I want to input a SQL script, so that I can retrieve information from the eMission database instead of my carbon calculation. | 
| DoS Attack | As a DoS attacker, I want to send multiple requests to the eMission database, so that it slows down service for innocent users. | 
| Identification & Authorization Failures | As a credential stuffer, I want to use a list of known users and possible passwords, so that I can gain access to one of their accounts. |
| Exploit a Security Misconfiguration | As a security prober, I want to exploit a security misconfiguration I found in a patch, so that I can exploit my access to their systems. | 
| Cryptographic Failures| As a hacker, I want to exploit cryptographic failures such as unencrypted data, so that I can gain information on users. | 
| Insecure Design | As a hacker, I want to exploit an insecure design element, so that the eMission reputation is tarnished. | 



### Abuse Case Diagram
<img width="1024" alt="Screenshot 2023-04-04 at 6 53 42 PM" src="https://user-images.githubusercontent.com/78003140/229947222-bcdf4bf1-2859-4bed-afcb-96b2f80aab8a.png">


---
### Technology PLan

| Technology | Experience Rating | 
|:-----------|:--------:|
| **_Mobile App Technologies_**| |
| React Native | Tutorial |
| Android Studio | None |
| Flutter | None |
| Iconic Framework | None |
|**_Location Technologies_**| | 
| Google Maps | None |
| Apple Maps | None |
| MapBox | None |
|**_Application and Web Development_** || 
| HTML | Extensive |
| Javascript | Extensive |
| JQuery Mobile | Moderate |
| **_Web Server Scripting_** |  | 
| SQL | Moderate |
| MongoDB | Moderate |

---

### Risk Analysis

| ID| Technical Risk| Mitigation|
| :------------- |:-------------|:----|
| Tech: R-1| Limited experience using mobile app technologies |Schedule time to work through online tutorials of technologies. (Android Studio, Flutter, Ionic Framework) |
|Tech: R-2    | Team is not experienced using Location tracking technologies.  | Schedule time to work through online tutorials of online technologies. |
| Tech: R-3 | Emission calculations are inaccurate. | Deliberate calculation and testing phases.  |
| Tech: R-4 | Any data we have is properly secured and stored. | Make use of Web Server and scripting tools that efficiently store product data. |
| Tech: R-5 | Inadequate testing does not cover requirements. | Detailed Walkthroughs and planning  |
| Tech: R-6 | Developers have limited time to work due to other classes. | Schedule time during the week for team to work on project free from distractions. |
| Tech: R-7 | The application is at risk of an injection attack. | Follow the [OWASP](https://owasp.org/www-project-top-ten/) guidlines for preventing injection attacks and the testing protocol. |
| Tech: R-8 | Insufficient verification/authentication of users | Using secure authentication practices. |


---
## Sprint Elaboration

### Object Analysis (Inputing Mileage)

---

### Design

Elaboration Class Diagram

---

### Elaboration Architecture

---

## Sprint Construction