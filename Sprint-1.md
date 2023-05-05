# Sprint Inception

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


___

### Architecture for Sprint 1
<img width="1423" alt="Screenshot 2023-04-11 at 7 38 17 PM" src="https://user-images.githubusercontent.com/78003140/231317892-156347f8-8503-4fdc-b21e-efa455064a80.png">


___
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

| **Abuse Case** | **Abuse Case Story** | 
|:---------|:--------|
|Phishing Attack | As a phishing attacker, I want to send users a fake email to join a club, so that I can redirect them to a fake eMission website to steal data. |
| SQL Injection| As a SQL injector, I want to input a SQL script, so that I can retrieve information from the eMission database instead of my carbon calculation. | 
| DoS Attack | As a DoS attacker, I want to send multiple requests to the eMission database, so that it slows down service for innocent users. | 
| Identification & Authorization Failures | As a credential stuffer, I want to use a list of known users and possible passwords, so that I can gain access to one of their accounts. |
| Exploit a Security Misconfiguration | As a security prober, I want to exploit a security misconfiguration I found in a patch, so that I can exploit my access to their systems. | 
| Cryptographic Failures| As a hacker, I want to exploit cryptographic failures such as unencrypted data, so that I can gain information on users. | 
| Insecure Design | As a hacker, I want to exploit an insecure design element, so that the eMission reputation is tarnished. | 



### Abuse Case Diagram

<img width="1024" alt="Screenshot 2023-04-04 at 6 53 42 PM" src="https://user-images.githubusercontent.com/78003140/230176382-4f393faf-a274-49f8-9970-951b5b4f56b0.png">

---
### Technology Plan

| Technology | Experience Rating | 
|:-----------|:--------:|
| **_Mobile App Technologies_**| |
| React Native | Tutorial |
|**_Location Technologies_**| | 
| Google Maps | None |
|**_Application and Web Development_** || 
| HTML | Extensive |
| Javascript | Extensive |
| JQuery Mobile | Moderate |
| **_Web Server Scripting_** |  | 
| SQL | Moderate |


---
# Sprint Elaboration

### Object Analysis (Inputing Mileage and Receiving Carbon Calculation)
![emission_diagram-3](https://user-images.githubusercontent.com/78003140/230173552-bfc08717-17f0-45b0-9aae-10d2b83a8a84.png)


---

### Activity Diagram
_SQL Injection Abuse Case_

![sprint1_activity_diagram](https://user-images.githubusercontent.com/78006078/236536827-4d1575a2-3619-4ed2-a73b-b0d2f0136a81.png)




---





### Design

_Elaboration Class Diagram_

![sprint1_class_diagram (1)](https://user-images.githubusercontent.com/78006078/231920674-d1c3eca7-3081-417a-8391-10a3e5438e2c.png)


---

### Elaboration Architecture
![image](https://user-images.githubusercontent.com/93751082/231321461-3d0a63fd-145d-4a5e-8e34-6d9651aaedac.png)

---

### Sprint 1 Acceptance Plan

#### Functionality Tested
After the completion of Sprint 1, the following functionality will be implemented:
- Mobile application capable of running on Android & IOS
- Input of Mileage
- Selection of vehicle year/make/model
- Report of carbon footprint based on input data


#### Testing Methodology 
An alpha test will be conducted by the developers to ensure that all required features have been properly implemented. For the test, the vehicles of the developers will be used. All functionality can be tested and inspected visually, and emission calculation can be manually verified.

#### Tutorial Link

https://www.youtube.com/watch?v=VozPNrt-LfE


---
# Sprint Construction


### Input Mileage & View Carbon Report

*Sequence Diagram*


![](https://cdn.discordapp.com/attachments/1072376311567372320/1096251320731713627/constructionscenario-2.png)


### Design

Class Design(Static Behavioral Design)

![class_diagram_mediatorpattern_ (1)](https://user-images.githubusercontent.com/78006078/234419142-f1dfaa23-bd46-4c9b-84fc-efd0559f517c.png)

UI Prototype Design

<img width="732" alt="Screenshot_2023-04-28_at_1 36 48_PM" src="https://user-images.githubusercontent.com/78003140/235362352-459e479a-2ed8-48f0-9b53-46d786eceeda.png">



Data Design

Data for application users, as well as for their vehicles. This is stored in a SQL database on our server, with users accessing data via request from their application.

![eMissionTables](https://user-images.githubusercontent.com/77996789/235476061-1ab75642-a3f5-47b5-af46-f7890b3eeb91.png)


Component & Deployment Design

<img width="553" alt="Screenshot 2023-05-01 at 10 30 29 AM" src="https://user-images.githubusercontent.com/78003140/235478468-93ae9315-0d95-4647-a15c-a93407b9c878.png">
