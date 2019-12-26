# Hyperparameters

* `rl_coach/rl_deepracer_coach_robomaker.py`

   ```
   ...
   estimator = RLEstimator(
       ...
       hyperparameters={
           ...
           "batch_size": 64,
           "beta_entropy": 0.01,
           "discount_factor": 0.999,
           "e_greedy_value": 0.05,
           "epsilon_steps": 10000,
           "exploration_type": "categorical",
           "loss_type": "mean squared error",
           "lr": 0.0003,
           "num_episodes_between_training": 20,
           "num_epochs": 10,
           "stack_size": 1,
           "term_cond_avg_score": 100000.0,
           "term_cond_max_episodes": 100000,
           ...
       },
       ...
   )
   ...
   ```

* Possible Values

   [Description of each hyperparameter](https://docs.aws.amazon.com/deepracer/latest/developerguide/deepracer-console-train-evaluate-models.html#deepracer-iteratively-adjust-hyperparameters)

   | Items | Values |
   | ------------- | ------------- |
   | batch_size | 64 |
   | num_epochs | 10 |
   | stack_size | 1 |
   | lr | 0.0003 |
   | exploration_type | categorical |
   | e_greedy_value | 0.05 |
   | epsilon_steps | 10000 |
   | beta_entropy | 0.01 |
   | discount_factor | 0.999 |
   | loss_type | `Mean squared error` or `huber` |
   | num_episodes_between_training | 20 |
   | term_cond_max_episodes | 100000 |
   | term_cond_avg_score | 100000 |

# Track

* `<minio_bucket_path>/custom_files/training_params.yaml`

   ```
   ---
   WORLD_NAME: "Vegas_track"
   ...
   ```

* `robomaker.env`

   ``` 
   ...
   WORLD_NAME=Vegas_track
   ...
   ```

* Where to find the track name

   All tracks available for training are inside `deepracer/simulation/aws-robomaker-sample-application-deepracer/simulation_ws/src/deepracer_simulation/worlds/` Simply put the filename (without `.world`) into `WORLD_NAME`

   **Make sure the value in these 2 files are same**