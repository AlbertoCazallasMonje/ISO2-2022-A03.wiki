The UDP plan provides the essential information about the work organization within the project. Within the development period, this document needs to be referenced and followed by all involved parties. The core components of UDP, such as the functional requirements, architecture, use cases, as well as estimations are established.

## 1 - System architecture
Based on a simplified architecture consisting of three components, we propose a server-client-client architecture for the production of the project. Within it, we omit a possible fourth component, the Pilgrimfy Owners App.

1) **Server application**<br>
Backend application managing the requests from the two client application. Needs to provide an interface to communicate with databases and handles the data management tasks for this architecture.
2) **Pilgrim's client application**<br>
Frontend application to be used by the Pilgrims. Allows access to the customer-sided functionality of the application.
3) **Business owner’s application**<br>
Frontend application to be used by owners of businesses that wish to offer services to Pilgrims. Allows access to the seller-sided functionality of the application.

## 2 - The development team
The development team consists of five workers:
* Alberto Cazallas Monje
* Marvin Schmidt
* Alejandro Durán De La Morena
* Alejandro García Chacón
* Andrés Castellanos Cantos

Each member of the team disposes of the **same set of skills** and the **same salary of 50€ per hour**. The work assignments will be carried out in two teams. We decided on creating two teams instead of just one due to the team-driven nature of this project. By doing this, we avoid that one person has to work on their own.

| Team | Members |
|------|---------------------------|
| Team #1 | Andrés Castellanos Cantos, Marvin Schmidt |
| Team #2 | Alberto Cazallas Monje, Alejandro Durán De La Morena, Alejandro García Chacón |

## 3 - Functional requirements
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

## 4 - Descriptions of functional requirements
In order to continue the planning process, we need to further specify the individual functionalities to be implemented. We need this information in order to estimate the importance and workload produced by each one in the further planning steps. 

* FR.1 - Login functionality to be used in both client apps, for pilgrims and business owners, handled by the server application.
* FR.2 - Ability to create a business to be advertised in the application by a business owner, including the possibility to add, edit, delete and display the information.
* FR.3 - Ability access the advertisement information about a business created by a business owner.
* FR.4 - Generation of a map and presentation of businesses in the database that are situated along the pilgrim's path.
* FR.5 - Ability to add comments on businesses, read and create answers to them (Business owners can only read and respond to comments).
* FR.6 - Ability for pilgrims to create blog entries and add, edit, delete and display its contents, such as photos and other resources.
* FR.7 - Based on the paths chosen by a pilgrim, the ability of business owners to specifically serve advertisements on their business


## 5 - Definition of Use Cases and Iterations
In accordance with the approach suggested by our supervisor, each defined functional requirement is mapped to exactly one use case, in order to keep the plan simple. Each iteration is also mapped to one use case in the same way.<br>

We also assign the priorities of our use cases using a simple scheme. The priority for each use case follows their natural requirements. For instance, as shown below, we assign **FR.1** the priority 1, as all other functional requirements are theoretically inaccessible without the login functionality present.


| FR # | UC #    | Iteration     | Priority     | Description             |
|------|-------|--------------|--------------|-----------------------------|
| FR.1 | UC.1     |Iteration 1       |      1    |Login                |
| FR.2 | UC.2     |Iteration 2       |      2    |Managing a business entry    |
| FR.3 | UC.3     |Iteration 3       |      3    |Access a business entry    |
| FR.4 | UC.4     |Iteration 4       |      3    |Pilgrim Stage Information    |
| FR.5 | UC.5     |Iteration 5       |      4    |Use the comments feature    |
| FR.6 | UC.6     |Iteration 6       |      5    |Managing a blog        |
| FR.7 | UC.7     |Iteration 7       |      5    |Make Offers to Pilgrims    |

Additionally, we need to assign each of these iterations, as well as **Iteration 0** and **Iteration 8** into their respective phases, as defined in the UDP scheme. We assign the iterations as follows:

<div align="left">
    <img src="https://github.com/AlbertoCazallasMonje/ISO2-2022-A03/blob/main/resources/images/wiki_assets/IECT_Iterations.jpg?raw=true" alt="Hand drawing, Assignment of iterations to UDP phases" style="border: 2px solid #000; max-height:500px;">
</div>

## 6 - General Use Case diagrams
We define a general use case diagram for each of the system's components (refer to section 1).

#### 6.1 Server Application

<div align="left">
    <img src="https://raw.githubusercontent.com/AlbertoCazallasMonje/ISO2-2022-A03/main/resources/images/wiki_assets/uc_diagram/UC_pt1.jpg" alt="General Use Case Diagram. Part 1." style="border: 2px solid #000; max-height:500px;">
</div>


#### 6.2 Pilgrim's Client Application

<div align="left">
    <img src="https://raw.githubusercontent.com/AlbertoCazallasMonje/ISO2-2022-A03/main/resources/images/wiki_assets/uc_diagram/UC_pt2.jpg" alt="General Use Case Diagram. Part 2." style="border: 2px solid #000; max-height:500px;">
</div>


#### 6.3 Business owner’s application

<div align="left">
    <img src="https://raw.githubusercontent.com/AlbertoCazallasMonje/ISO2-2022-A03/main/resources/images/wiki_assets/uc_diagram/UC_pt3.jpg" alt="General Use Case Diagram. Part 3." style="border: 2px solid #000; max-height:500px;">
</div>


## 7 - Time estimation

Based on the descriptions of each functional requirement to be completed in each iteration, we need to estimate the working time in **hours** for each one. Since the functional requirements are shared in between the different parts of the architecture, we first estimate the efforts for each functional requirement in their respective components. We then summarize the workload in hours using functional grouping to further utilize them in the concrete planning in the calendar.

#### 7.1 Server Application

| FR # | UC #    | Description            | Prio | R   | A   | D   | I   | T   | Total |
|------|-------|-----------------------------|------|-----|-----|-----|-----|-----|------|
| FR.1 | UC.1     | Login               |  1   |     |     |     |     |     |      |
| FR.2 | UC.2     | Managing a business entry       |  2   |     |     |     |     |     |      |
| FR.3 | UC.3     | Access a business entry       |  3   |     |     |     |     |     |      |
| FR.4 | UC.4     | Pilgrim Stage Information       |  3   |     |     |     |     |     |      |
| FR.5 | UC.5     | Use the comments feature       |  4   |     |     |     |     |     |      |
| FR.6 | UC.6     | Managing a blog           |  5   |     |     |     |     |     |      |
| FR.7 | UC.7     | Make Offers to Pilgrims      |  5   |     |     |     |     |     |      |

#### 7.2 Pilgrim's Client Application

| FR # | UC #    | Description            | Prio | R   | A   | D  | I   | T   | Total |
|------|-------|-----------------------------|------|-----|-----|----|-----|-----|------|
| FR.1 | UC.1     | Login               |  1   |     |     |    |     |     |      |
| FR.3 | UC.3     | Access a business entry       |  3   |     |     |    |     |     |      |
| FR.4 | UC.4     | Pilgrim Stage Information       |  3   |     |     |    |     |     |      |
| FR.5 | UC.5     | Use the comments feature       |  4   |     |     |    |     |     |      |
| FR.6 | UC.6     | Managing a blog           |  5   |     |     |    |     |     |      |

#### 7.3 Business owner’s application

| FR # | UC #    | Description            | Prio | R   | A   | D  | I   | T   | Total |
|------|-------|-----------------------------|------|-----|-----|----|-----|-----|------|
| FR.1 | UC.1     | Login               |  1   |     |     |    |     |     |      |
| FR.2 | UC.2     | Managing a business entry       |  2   |     |     |    |     |     |      |
| FR.5 | UC.5     | Use the comments feature       |  4   |     |     |    |     |     |      |
| FR.7 | UC.7     | Make Offers to Pilgrims      |  5   |     |     |    |     |     |      |

#### 7.4 Functional Grouping

| FR # | UC #    | Description            | Prio | R   | A   | D   | I   | T   | Total |
|------|-------|-----------------------------|------|-----|-----|-----|-----|-----|-------|
| FR.1 | UC.1     | Login               |  1   | 6   | 7   | 22  | 30  | 8   |73     |
| FR.2 | UC.2     | Managing a business entry       |  2   | 6   | 7   | 20  | 28  | 8   |69     |
| FR.3 | UC.3     | Access a business entry       |  3   | 5   | 6   | 15  | 22  | 5,4 |53,4   |
| FR.4 | UC.4     | Pilgrim Stage Information       |  3   | 5   | 6   | 15  | 22  | 6   |54     |
| FR.5 | UC.5     | Use the comments feature       |  4   | 3,6 | 4,5 | 9   | 12  | 5,4 |34,5   |
| FR.6 | UC.6     | Managing a blog           |  4   | 3,6 | 4,5 | 9   | 12  | 5,4 |34,5   |
| FR.7 | UC.7     | Make Offers to Pilgrims      |  4   | 3,6 | 4,5 | 9   | 12  | 5,4 |34,5   |

#### 7.5 Calendar

<div align="left">
    <img src="https://github.com/AlbertoCazallasMonje/ISO2-2022-A03/blob/main/resources/images/wiki_assets/time_planning/HISTORY.jpg?raw=true" alt="Time Estimation, Calendar, Legend" style="border: 2px solid #000; max-height:80px;">
</div>

<div align="left">
    <img src="https://github.com/AlbertoCazallasMonje/ISO2-2022-A03/blob/main/resources/images/wiki_assets/time_planning/NOV.jpg?raw=true" alt="Time Estimation, Calendar, Legend" style="border: 2px solid #000; max-height:800px;">
</div>

<div align="left">
    <img src="https://github.com/AlbertoCazallasMonje/ISO2-2022-A03/blob/main/resources/images/wiki_assets/time_planning/DECEMBER.jpg?raw=true" alt="Time Estimation, Calendar, Legend" style="border: 2px solid #000; max-height:800px;">
</div>

## 8 - Cost estimation

As defined in section 2, each hour of work time costs 50€. Using the total number of required working hours defined in section 7.4, we can calculate the costs for the execution of each functional requirement, or in this case, iteration:

| Iteration | Total Number of work hours    |  Cost     |
|-----------|-------------------------------|-----------|
| 1         | 73                            |  3.650€   |
| 2         | 69                            |  3.450€   |
| 3         | 53,4                          |  2.670€   |
| 4         | 54                            |  2.700€   |
| 5         | 34,5                          |  1.725€   |
| 6         | 34,5                          |  1.725€   |
| 7         | 34,5                          |  1.725€   |


Also, we need to consider the costs for the first iteration (**Iteration 0**), as well as the last phase (**Iteration 8**). For this project, we make this following assumption:
* Iteration 0 : 1.500€
* Iteration 8 : 1.000€

The total cost of the project amounts to **20.145€**.