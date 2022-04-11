## Table of Contents
| S.No      | Description |
| ----------- | ----------- |
| 1.      | [Goals](https://github.com/SakshamHaryana-SE/dst/wiki/HLD----AMJ#Goal) |
| 2.   | [Use Cases](https://github.com/SakshamHaryana-SE/dst/wiki/HLD----AMJ#Use-Cases) |
| 3.   | [Block Diagram](https://github.com/SakshamHaryana-SE/dst/wiki/HLD----AMJ#Block-Diagram) |
| 4.   | [Wireframes](https://github.com/SakshamHaryana-SE/dst/wiki/HLD----AMJ#Wireframes) |
| 5.   | [Schemas](https://github.com/SakshamHaryana-SE/dst/wiki/HLD----AMJ#Schemas) |
| 6.   | [Non-Functional Estimates](https://github.com/SakshamHaryana-SE/dst/wiki/HLD----AMJ#Non-Functional-Estimates) |

***

## Sample UIs 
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
## HLD Flow Diagram

<img width="487" alt="Data Flow Diagram" src="https://user-images.githubusercontent.com/7413816/162720848-e338983d-a972-48a6-8d18-bcf12044fb85.png">

The UI will output a [cron expression](https://docs.oracle.com/cd/E12058_01/doc/doc.1014/e12030/cron_expressions.htm) that will be sent to a scheduler with a `botId`. The same will be saved in the `schedule` table as well - which will allow us to manage the schedules and only the `live` ones are scheduled. This entity should allow for CRUD APIs which are standard for other entities. This will decouple `creation` and making it `live` allowing for a `draft` version of a schedule.

The sample schema for the table is shown below.

![DB Schema (1)](https://user-images.githubusercontent.com/7413816/162722548-25117fdf-ffe5-42bf-bde9-6863ddab17d6.jpg)