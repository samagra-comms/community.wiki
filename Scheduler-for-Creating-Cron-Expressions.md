## Table of Contents
| S.No | Description |
| ---- | ----------- |
| 1.   | [Wireframes](https://github.com/samagra-comms/community/wiki/Scheduler-for-Creating-Cron-Expressions#wireframes) |
| 2.   | [Block Diagram](https://github.com/samagra-comms/community/wiki/Scheduler-for-Creating-Cron-Expressions#block-diagram) |
| 3.   | [Schemas](https://github.com/samagra-comms/community/wiki/Scheduler-for-Creating-Cron-Expressions#block-diagram) |
| 4.   | [Non-Functional Estimates](https://github.com/samagra-comms/community/wiki/Scheduler-for-Creating-Cron-Expressions#non-functional-estimates) |

***

## Wireframes
Taken from - firebase compose notification.
* Recurring
    
  - Daily Cron
    <br/>
    <br/> 
    <img width="487" alt="Daily Cron" src="https://user-images.githubusercontent.com/7413816/162715735-f5b23c93-7f55-4ea7-a4d6-a486d54abca2.png">
    <br/>  
    <br/>   
  - Certain Days of a Week
    <br/>
    <br/> 
    <img width="487" alt="Certain Days of a Week" src="https://user-images.githubusercontent.com/7413816/162716270-15dcfd2a-c09d-485a-b161-c7832bc7a667.png">
    <br/>
    <br/> 
* Scheduling for fixed Day and Time - one time
    <br/>
    <br/>
      <img width="487" alt="Scheduling for a Certain Day" src="https://user-images.githubusercontent.com/7413816/162715814-6b67add2-4908-4cc9-8e6d-f1bb404bea57.png">


***
## Block-Diagram

<img width="487" alt="Data Flow Diagram" src="https://user-images.githubusercontent.com/7413816/162720848-e338983d-a972-48a6-8d18-bcf12044fb85.png">

The UI will output a [cron expression](https://docs.oracle.com/cd/E12058_01/doc/doc.1014/e12030/cron_expressions.htm) that will be sent to a scheduler with a `botId`. The same will be saved in the `schedule` table as well - which will allow us to manage the schedules and only the `live` ones are scheduled. This entity should allow for CRUD APIs which are standard for other entities. This will decouple `creation` and making it `live` allowing for a `draft` version of a schedule.


### Questions
#### 1. Why is Scheduler a new service rather than being part of `uci-api`?
`Scheduler` will be a new service [based on NestJS](https://docs.nestjs.com/techniques/queues) that will manage invocations for Broadcasts, etc. This is done as a separate service rather than the existing `uci-api` service so
- that there is no single point of failure and 
- single responsibility principle 
- can be used as a webhook management lego block that can be used elsewhere
- will allow us to manage `service` invocations ahead of time which is not part of the `uci-api` which is just a controller for inbound information without any scheduling.

#### 2. What kind of scale can we expect from this?
[BullMQ](https://github.com/taskforcesh/bullmq) has done [its own benchmarks](https://github.com/taskforcesh/bullmq-bench) which suggest that it should be able to handle 5k requests per second but my own benchmarks suggest there would be a hit of 4-5x on this and a single instance should be able to manage 800-1000 schedule creation and start every second.

***

## Schemas

![DB Schema (1)](https://user-images.githubusercontent.com/7413816/162722548-25117fdf-ffe5-42bf-bde9-6863ddab17d6.jpg)

***

## Non-Functional Estimates

### Owners
1. Frontend - Manoj
2. Backend - Tanisha