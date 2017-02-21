# Welcome to the Osborn wiki!

## Data Strutucture

### Model

![Alt text](http://g.gravizo.com/svg?@startuml;%20title%20Model%20Diagram;%20class%20ResourceSchema%20{;%20+String%20name;%20+String%20code;%20+String%20position;%20+Boolean%20active;%20};%20class%20ProjectSchema%20{;%20+String%20name;%20+String%20nickname;%20+String%20description;%20+String%20code;%20+String%20status;%20+String%20entity;%20+String%20team;%20+Date%20start_date;%20+Date%20end_date;%20};%20class%20AllocationSchema%20{;%20+Resource%20resource;%20+Project%20project;%20+Date%20start_date;%20+Date%20end_date;%20+Number%20hours;%20};%20ResourceSchema%20-left-%20AllocationSchema;%20AllocationSchema%20-left-%20ProjectSchema;%20@enduml;)