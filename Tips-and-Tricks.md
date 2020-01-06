# Better utilize disk space

## Introduction

   Both SageMaker and RoboMaker save checkpoint files in their own container, which is redundant as those files are being saved inside your bucket. 

   Another problem is that SageMaker always deletes old checkpoint files (default to keeping recent 4), which many people are not happy with.

   Instead, we can disable containers caching checkpoint files, and increase the number of checkpoints to keep in the bucket, as to better use our disk space

## How to do that

   1. Disable caching inside container

      Change the code in these 2 files

      1. `rl_coach/src/markov/multi_agent_coach/multi_agent_graph_manager.py`
   
      1. `simulation/aws-robomaker-sample-application-deepracer/simulation_ws/src/sagemaker_rl_agent/markov/multi_agent_coach/multi_agent_graph_manager.py `

      ```
      class MultiAgentGraphManager(object):
          ...
          def __init__(...):
              ...
              self.num_checkpoints_to_keep = 4    # Change the value to 0
      ```

   1. Increase number of checkpoints to keep inside the bucket

      `rl_coach/src/markov/s3_boto_data_store.py`

      ```
      ...
      NUM_MODELS_TO_KEEP = 4   # Change this value to the number you want (i.e. How many recent checkpoints you want to keep)
      ...
      ```