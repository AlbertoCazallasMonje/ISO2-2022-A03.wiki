## 1 - Definition of branches
7 different branches per iteration. We are going to work in several iterations at the same time, and we have 2 modules (server and client) for each iteration including the testing part.
* Alpha release (1 branch).
* Beta release (1 branch).
* Documentation (1 branch).<br>For keeping track to all visual paradigm files.
* Main branch.<br>When one iteration has finished, it will merge its branch with the main so we can manage dependencies.

## 2 - Versions Numbers

For each contribution, we will use a concrete format for the version of each component of the project. 

The version numbers will be initialized at 0.0.0 following the (M.m.p) structure. For each iteration, all of the necessary items will increase the minor number by one unit. So for example, at the first contribution for one of the modules (one module per iteration) the version that it will have once it has been merged will be 0.1.0.

If any kind of patch does not change the functionality or relationship with other components, the patch value will be increased by one unit (one unit per change).

So the distribution of versions expected for the project will be the following one: 

#### 2.1 - Iteration 1: v 0.0.0 to v 0.1.0

In the first iteration the “login” functionality will be implemented, so minor values will be changed by one unit. If any kind of error or change is suggested on testing phase, the patch value will be incremented as many times as errors found. 

#### 2.2 - Iteration 2: v 0.1.0 to v 0.2.0

By the end of this iteration, the "Managing a business entry" will be implemented, as a result, we will increase the version value by one unit. If any kind of error or change is suggested on testing phase, the patch value will be incremented as many times as errors found. 

#### 2.3 - Iteration 3: v 0.2.0 to v 0.3.0

In this iteration the team will be working on "Access to a business entry” functionality. Once this is implemented, we will increase the minor value by one unit. If any kind of error or change is suggested on testing phase, the patch value will be incremented as many times as errors found. 


#### 2.4 - Iteration 4: v 0.3.0 to v 0.4.0

In the fourth iteration, the “Pilgrims Stage information" will be implemented, and minor values will be increased by one unit. If any kind of error or change is suggested on testing phase, the patch value will be incremented as many times as errors found. 

#### 2.5 - Iteration 5: v 0.4.0 to v 0.5.0

In this iteration, the team will work on ”Use the comments feature”implementation. The minor value will be incremented by one unit. If any kind of error or change is suggested on testing phase, the patch value will be incremented as many times as errors found. 

#### 2.6 - Iteration 6: v 0.5.0 to v 0.6.0
    
For this iteration the team will be working on the “Managing a blog” feature. By the end of this stage, the minor value will be incremented by one unit. If any kind of error or change is suggested on testing phase, the patch value will be incremented as many times as errors found. 

#### 2.7 - Iteration 7: v 0.6.0 to v 0.7.0

This will be the last iteration and the “Make offers to Pilgrims” feature will be finished at the end of the iteration. We will increase the minor value by one unit as well. If any kind of error or change is suggested on testing phase, the patch value will be incremented as many times as errors found. 


## 3 - Transactions between branches

**TODO**

## 4 - Versions of classes

The team has decided that the version of each class of the project will be decided by the sub-team which is in charge of that concrete iteration. This number must follow the rules that have been established on point 2 second paragraph. 

By doing this, we can control not only the version of the general project but also the version of each class. So if any minor change is applied to any class, we would update its minor value and also the patch value of the general project. 


## 5 - Specify Versions of VPP Files

The team has decided that the version of the visual paradigm files will match the version of the class. 

Even if the change is not fully represented in the use case diagram (as this change could be something more specific of the code), we can make sure that we are tracking properly the changes that are being done to the classes and give us the opportunity to think if the change makes sense. 
 
## 6 - Releases plan
We plan to do 3 different releases:
* Alpha version.<br>This will have almost all functionalities, but we expect errors in this version. The first version will be 1.0.1-alpha, and it is going to be released 20th of December.
* Beta version.<br>This will have all functionalities working, we can expect small errors in this version. The first version will be 1.0.2-beta, and it is going to be released 21st of December.
* Commercial Release<br>The commercial release of the software will be released when all errors are fixed. The first version will be 1.0.0, and it is going to be released 23rd of December. After this, there will be some error fixes after the final release (maintenance of the software).