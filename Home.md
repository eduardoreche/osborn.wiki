# Welcome to the Osborn wiki!

## Data Strutucture

### Model

![Alt text](https://g.gravizo.com/g?
/**
*@opt all
**/
class Resource {
  public String name;
  public String code;
  public String position;
  public Boolean active;
}
/**
*@opt all
**/
class Project {
  public String name;
  public String nickname;
  public String description;
  public String code;
  public String status;
  public String entity;
  public String team;
  public Date start_date;
  public Date end_date;
}
/**
*@opt all
**/
class Allocation {
  public Project project;
  public Resource resource;
  public Date start_date;
  public Date end_date;
}
)