A Project Task is made of the following components

## Identifiers
Each Task has the following identifiers:
### Task ID
a UUID guaranteed to be unique among machines globally 

### Task Name 
A user friendly task name

### Friendly ID
A sequential numeric ID per project 

## Timings 
There are two groups of timings
### Actual Timing 
That is tracked after the actual execution of a task. and it is made of the following:
* Actual Start Date/Time
* Actual End Date/Time
* Actual duration 
### Estimate Timings 
It is one of the following options:
#### No Estimates
This is the most basic (non-efficient) type of project. Where actual tasks are tracked after execution with no estimates. 
This can be useful only while observing a project, and building the model to learn how those projects work.
 
#### Single Estimate
The typical project planning type, that would put in a single Estimate start date, end date and duration per task. 
When reporting project statistics, it will be calculated against this number along with the actual.

#### Best Worst Estimates
A more flexible time estimate, that would place estimates in an upper and a lower bound of estimated dates. 

#### Best Worst and Average Estimates
Uncle Bob's type of estimates; That would calculate time estimate (from experience) using the formula:
Mean Estimate Time = (Best + Worst + 4 * Average) / 6 

#### Statistical Model 
Provide estimates in terms of a mean and a standard deviation 

## Cost 
Similar to time estimate, but instead 
### Actual Cost
### Estimate Cost 

## Consumables/Materials  
## Resources 
### Equipment 
### Executors 
## Status 

## Notes 

## Parent Task
## Sub Tasks
## Prerequisites
## Dependent Tasks 