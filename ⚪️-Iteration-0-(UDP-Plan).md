The UDP plan provides the essential information about the work organization within the project. Within the development period, this document needs to be referenced and followed by all involved parties. The core components of UDP, such as the functional requirements, architecture, use cases, as well as estimations are established.

## 1 - System architecture
Based on a simplified architecture consisting of three components, we propose a server-client-client architecture for the production of the project. Within it, we omit a possible fourth component, the Pilgrimfy Owners App.

1) **Server application**<br>
Backend application managing the requests from the two client application. Needs to provide an interface to communicate with databases and handles the data management tasks for this architecture.
2) **Pilgrim's client application**<br>
Frontend application to be used by the Pilgrims. Allows access to the customer-sided functionality of the application.
3) **Business owner’s application**<br>
Frontend application to be used by owners of businesses that wish to offer services to Pilgrims. Allows access to the seller-sided functionality of the application.

## 2 - Functional requirements
Based on the aforementioned architecture, we establish the following functional requirements. In our design of these requirements, we emphasize the simple descriptions of the tasks in order to make them easier to understand.

Note, that some functional requirements form part of multiple components, as indicted below.

| FR # | Description               | Server application | Pilgrim's application | Business owner's application |
|------|---------------------------|--------------------|-----------------------|------------------------------|
| FR.1 | Login                     | ✓                  | ✓                     | ✓                            |
| FR.2 | Managing a business entry | ✓                  |                       | ✓                            |
| FR.3 | Access a business entry   | ✓                  | ✓                     |                              |
| FR.4 | Pilgrim Stage Information | ✓                  | ✓                     |                              |
| FR.5 | Use the comments feature  | ✓                  | ✓                     | ✓                            |
| FR.6 | Managing a blog           | ✓                  | ✓                     |                              |
| FR.7 | Make Offers to Pilgrims   | ✓                  |                       | ✓                            |


## 3 - The development team
The development team consists of five workers:
* Alberto Cazallas Monje
* Marvin Schmidt
* Alejandro Durán De La Morena
* Alejandro García Chacón
* Andrés Castellanos Cantos

Each member of the team disposes of the **same set of skills** and the **same salary**. The work assignments will be carried out in two teams. We decided on creating two teams instead of just one due to the team-driven nature of this project. By doing this, we avoid that one person has to work on their own.

| Team | Members |
|------|---------------------------|
| Team #1 | Andrés Castellanos Cantos, Marvin Schmidt |
| Team #2 | Alberto Cazallas Monje, Alejandro Durán De La Morena, Alejandro García Chacón |


## 4 - Definition of Use Cases

### 4.1 Explanation of functional requirements
In accordance with the approach suggested by our supervisor, each defined functional requirement is mapped to exactly one use case, in order to keep the plan simple. As mentioned above in section 2, we need to define the concrete functionality before continuing.

* FR.1 - 
* FR.2 - 
* FR.3 - 
* FR.4 - 
* FR.5 - 
* FR.6 - 
* FR.7 - 

## 5 - Definition of Iterations

## 6 - General Use Case diagrams

## 7 - Time estimation

## 8 - Cost estimation

## 9 - Annotations