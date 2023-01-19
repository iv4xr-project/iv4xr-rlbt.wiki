## __RLbT__

Welcome to the __RLbT__ wiki!

__RLbT__ is a tool that applies curiosity-based Reinforcement Learning for automated testing of games. __RLbT__ represents high level actions in the game, such as interacting with an entity or moving to an entity, as possible choices for the RL agent and the corresponding reward is computed based on the resulting state after the action has been performed. __RLbT__ does explorative testing to increase coverage of the game under test, hence the reward function tries to encourage the RL agent to explore as much new areas of the game as possible, hence the agent is encouraged to be curious. __RLbT__ keeps track of the coverage information as well as additional data, such as the agent's positions for calculating spatial coverage, and reports it at the end of the exploration session.

__RLbT__ works in two different modes: 1) single-agent mode and 2) multi-agent mode. In the single agent mode, a single player is deployed in the game and performs actions, while in the multi-agent mode multiple agents are deployed. In the later case, the agents are specialised into active and passive (observer) agents. The active agent (typically there would be one per session) performs the actions in the game environment while the passive agents observe the environment and report their observations to the active agent. 

### Document structure

- [First run](https://github.com/iv4xr-project/iv4xr-rlbt/wiki#first-run--)
- [__RLBT__ output](https://github.com/iv4xr-project/iv4xr-rlbt/wiki#rlbt-output--)
- [__RLBT__ parameters](https://github.com/iv4xr-project/iv4xr-rlbt/wiki#rlbt-parameters-)
- Supported systems
  - [LabRecruits](https://github.com/iv4xr-project/iv4xr-rlbt/wiki#labrecruit-example-)
- [References](https://github.com/iv4xr-project/iv4xr-rlbt/wiki#references-)

### First run  <a name="firstRun"></a>
__RLBT__ build is managed by Maven, and it should suffice to run the following command from the project root:

> mvn clean package -DskipTests

which should perform a basic build and produce an executable jar `iv4xr-rlbt-x.x-jar-with-dependencies.jar` in the `target` folder. 
To have a flavour of RLBT (Single-agent mode) run the following command

    java -jar target/iv4xr-rlbt-x.x-jar-with-dependencies.jar -trainingMode -burlapConfig src/test/resources/configurations/burlap_test.config -sutConfig src/test/resources/configurations/lrLevelSingleAgent.config.config
	
To have a flavour of RLBT (Multi-agent mode) run the following command
	
	java -jar target/iv4xr-rlbt-x.x-jar-with-dependencies.jar -multiagentTrainingMode -burlapConfig src/test/resources/configurations/burlap_test.config -sutConfig src/test/resources/configurations/lrLevelMultiAgent.config

This launches RLBT on a simple example model distributed with the package. If all works correctly, the tool prints the log messages and 
creates the folder *rlbt-files*. The output files are stored in subfolder: *results/$level-name$/$trainingmode$/$timestamp$*. 

### __RLBT__ output  <a name="rlbtOutput"></a>
By default, __RLBT__ creates a folder named *rlbt-files* in the same location __RLBT__ is run. 
Results of __RLBT__ running on a *$level-name$* on a specific training *$mode$* on a specific *$timestamp$* are stored inside Folder *rlbt-files* in the 
following sub-folder: *results/$level-name$/$mode$/$timestamp$*. 
__RLBT__ produces the following output files: 

- *episodesummary.csv*: containing the summary of training episodes including
   - *number of action performed* in each episode
   - *total reward/penalty obtained* in each episode
   - *entity coverage* achieved per episode and globally : measured by the percentage of elements that the agent is able to interact with during the training session
   - *time* : training time