In accordance with quality assurance, we'll be deciding on a set of three Quality Characteristics to focus on during this project. Generally, following the ISO 25010 standard, we can choose between eight main Quality Characteristics:

* Functional Adequacy
* Reliability
* Security
* Compatibility
* Portability
* Maintainability
* Performance Efficiency
* Usage Capacity

The Quality Characteristics we want to choose for our project must fit its main goals and have a close relationship to each other. In other words, our choice must match the project.

We decided to focus on these three characteristics:

### Quality Characteristic #1 - **Reliability**
Mainly, we want to focus on **Reliability**. More specifically, the *Availablility* and *Fault Tolerance* of our system needs to be high. 

In the first place, just like any other commercialized application, a considerable investment is at stake in regards to this software. This means that we need to put the reliability of this software first, above anything else. Assuming a fault in our systems leading to data loss, the missing income from business owners might end up leading the customer into bankruptcy. As a consequence, it also affects the software development company, taking the warranty law into account.

We aim to achieve this goal by implementing fault resistant systems using redundant data storage, backup servers, reliable cloud services and so on.

### Quality Characteristic #2 - **Portability**
As a second point, the **Portability** or the system to be implemented is of great significance as well. The application, mainly the Pilgrimfy Pilgrim Application, needs good *Capabilities to be installed* on different kinds of devices.

This characteristic is intuitive to understand, as the main goal to be realized within this app is the guidance of pilgrims on their route. This task requires, of course, a mobile phone. So, considering the vastly different types of phones on the market right now, we need to think about the compatibility of our application with as many of them as possible.

We also need to consider *Adaptability*. In a stable environment, such as an application mainly used at home, we might have little to no variance in important factors, such as internet connection. With this application however, we can assume that the user is traveling in remote places leading to bad internet and GPS reception, for example. This needs to be kept in mind throughout the development. For example, we might need to focus on caching techniques that require the usage of internet only a few times during the pilgrim journey. This also affects the design decisions revolving around the application, as a user might not want to click tiny buttons while hiking through rough terrain.

### Quality Characteristic #3 - **Security**
Our focus on **Security** in all regards of the CIA triangle (*Confidentiality*, *Integrity*, *Authenticity*) mainly tackles potential issues on the business end. Just like we've explained in our reasoning of the Reliablility aspect, we need to protect the businesses advertising their products and services.

Alongside possible server errors or data losses, we also need to secure the application from outside entities. For example, if there was no security in place and the manipulation of businesses was easy, business owners might sue our client for publishing untrue information. 

Furthermore, we need to guarantee the integrity of data to guarantee the safety of pilgrims on their route. The misguidance of pilgrims on their journey due to bad or even rogue information would be desastorous.

This goal may be achieved by adhering to common security guidelines during all communications with servers, databases and outside sources. In all regards, a security specialized worker should probe the system for failure points, if possible.
