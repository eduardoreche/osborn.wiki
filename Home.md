# Welcome to the Osborn wiki!

## Data Strutucture

### Model

![Alt text](http://g.gravizo.com/g?
  @startuml title Model Diagram class ResourceSchema { +String name +String code +String position +Boolean active} class ProjectSchema { +String name +String nickname +String description +String code +String status +String entity +String team +Date start_date +Date end_date} class AllocationSchema { +Resource resource +Project project +Date start_date +Date end_date +Number hours } ResourceSchema -- AllocationSchema AllocationSchema -- ProjectSchema @enduml)

![Alt text](http://g.gravizo.com/g?
  digraph G {
    aize ="4,4";
    main [shape=box];
    main -> parse [weight=8];
    parse -> execute;
    main -> init [style=dotted];
    main -> cleanup;
    execute -> { make_string; printf}
    init -> make_string;
    edge [color=red];
    main -> printf [style=bold,label="100 times"];
    make_string [label="make a string"];
    node [shape=box,style=filled,color=".7 .3 1.0"];
    execute -> compare;
  }
)