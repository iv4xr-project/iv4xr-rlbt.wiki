## __RLbT__

Welcome to the __RLbT__ wiki!

__RLbT__ is a tool that applies curiosity-based Reinforcement Learning for automated testing of games. __RLbT__ represents high level actions in the game, such as interacting with an entity or moving to an entity, as possible choices for the RL agent and the corresponding reward is computed based on the resulting state after the action has been performed. __RLbT__ does explorative testing to increase coverage of the game under test, hence the reward function tries to encourage the RL agent to explore as much new areas of the game as possible, hence the agent is encouraged to be curious. __RLbT__ keeps track of the coverage information as well as additional data, such as the agent's positions for calculating spatial coverage, and reports it at the end of the exploration session.

__RLbT__ works in two different modes: 1) single-agent mode and 2) multi-agent mode. In the single agent mode, a single player is deployed in the game and performs actions, while in the multi-agent mode multiple agents are deployed. In the later case, the agents are specialised into active and passive (observer) agents. The active agent (typically there would be one per session) performs the actions in the game environment while the passive agents observe the environment and report their observations to the active agent. 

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
