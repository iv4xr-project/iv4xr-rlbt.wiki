## RLBT

Welcome to the RLBT wiki!

RLBT is a tool RLbT that applies the curiosity-based Reinforcement Learning solution for automated testing of games. 

### Document structure

- [First run](https://github.com/iv4xr-project/iv4xr-rlbt/wiki#first-run--)
- [LabRecruits example](https://github.com/iv4xr-project/iv4xr-rlbt/wiki#labrecruit-example-)
- [__RLBT__ output](https://github.com/iv4xr-project/iv4xr-rlbt/wiki#rlbt-output-)
- [__RLBT__ parameters](https://github.com/iv4xr-project/iv4xr-rlbt/wiki#rlbt-parameters-)
- Supported systems
  - [Lab Recruits](./LabRecruits)
- [References](https://github.com/iv4xr-project/iv4xr-rlbt/wiki#references-)

### First run  <a name="firstRun"></a>
__RLBT__ build is managed by Maven, and it should suffice to run the following command from the project root:

> mvn clean package -DskipTests

which should perform a basic build and produce an executable jar `RLBT-x.x.x-jar-with-dependencies.jar` in the `target` folder. 
To have a flavour of RLBT run the following command

> java -jar target/RLBT-x.x.x-jar-with-dependencies.jar -sbt

This launches __RLBT__ on a simple example model distributed with the package. If all works correctly, the tool prints the message 

> Coverage calculation: 100.0%

and creates the folder *rlbt-files*, with one subfolder: *results*.
