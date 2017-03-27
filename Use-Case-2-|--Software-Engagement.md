[Home](https://github.com/Hackers-To-Engineers/semester-project-team-17/wiki)

##### Contributors: Ryan Lapeyre, Calvin Wallis, Kynan Justis

#### Title
Comparing Github Commits with Other Projects

#### Description
The goal of this use case is to pull data form GHData and compare commit numbers with other projects in active development. This query would allow our users to compare active GitHub projects and compare the frequency and detail of commits to each project. There would be various uses for this action, as there you can go down the rabbit hole and comb through each individual commit and what it entails, or you can just look at the frequency of commits in a pleasing graph. 



#### Triggers 
1. A need for visual comparison between active projects, whether it's internally in a company of between two or more users on GitHub. 
2. A requirement for a numerical representations of commits between two or more projects.



#### Actors

* GitHub users 
* Open source project stakeholders 
* Corporations

#### Preconditions
* The users must be on active. 
* The projects must be in active development.
* There must be a query made to our system. 


#### Main Success Scenario
* The user is able to make apt comparisons between GitHub projects based on the information received. 
* User is able to look at the health of a GitHub project and make any decisions based off it.



#### Alternate Success Scenarios
* A user see that a project is thriving and decides to contribute to it.
* When comparing internal projects, a corporation is delighted by the amount of commits to their projects in research and development.



#### Failed End Condition 
* The other project(s) the user is comparing to does not exist. 
* The project(s) do not have any commits to compare. 

#### Extensions
* 1-1. The project the user is comparing with is set in private mode. 
* 1-2. A message is displayed to the user indicating that the repository is private and is unavailable for comparison.
* 1-3. User is then given the option to look for a different repository.

<br>

* 2-1. The user tries to compare their project with itself.
* 2-2. A message is displayed to the user indicating that no comparisons can be made with the same repository.
* 2-3. User is then given a request to pick a valid repository. 



#### Steps of Execution

1) User wants to compare their active GitHub project with one or more others.

2) User queries our system with the names of their GitHub project and the name of the project in comparison. 

3) A graph is displayed from the two projects showing relevant data comparisons.

4) Along with the graph, the frequency of commits is displayed as well.

5) User obtains relevant information they needed from the query.


![Imgur](http://i.imgur.com/GVEnp67.png)