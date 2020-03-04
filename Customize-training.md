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

# Action space

   * `<minio_bucket_path>/custom_files/model_metadata.json`

      ```
      {
          "action_space": [
              {
                  "steering_angle": -30,
                  "speed": 0.4,
                  "index": 0
              },
              {
                  "steering_angle": -30,
                  "speed": 0.8,
                  "index": 1
              },
              ...
          ],
          ...
      }
      ```

   * Make sure `index` is starting from 0 and in increment of 1

# Reward function

   * Save your reward function into `<minio_bucket_path>/custom_files/reward.py`

   * Learn more about reward function here: [AWS DeepRacer Reward Function Referenc](https://docs.aws.amazon.com/deepracer/latest/developerguide/deepracer-reward-function-reference.html)

# Vehicle mod specifications

   For more detail, please read: [Understand Sensors Enabling Racing Types Supported by AWS DeepRacer](https://docs.aws.amazon.com/deepracer/latest/developerguide/deepracer-choose-race-type.html)

   * `<minio_bucket_path>/custom_files/model_metadata.json`

      ```
      {
          "action_space": [
              ...
          ],
          "sensor": [
              "LIDAR",
              "STEREO_CAMERAS"
          ],
          "neural_network": "DEEP_CONVOLUTIONAL_NETWORK_SHALLOW",
          ...
      }
      ```

      * `sensor`

         | Option | Value |
         | --- | --- |
         | Single Camera | `FRONT_FACING_CAMERA` |
         | Stereo camera | `STEREO_CAMERAS` |
         | LIDAR sensor | `LIDAR` |

         Examples:

         1. Single camera with a LIDAR sensor

            ```
            "sensor": [
                "LIDAR",
                "FRONT_FACING_CAMERA"
            ],
            ```

         1. Single camera without LIDAR sensor

            ```
            "sensor": [
                "FRONT_FACING_CAMERA"
            ],
            ```

         1. Stereo camera with a LIDAR sensor

            ```
            "sensor": [
                "LIDAR",
                "STEREO_CAMERAS"
            ],
            ```

      * `neural_network`

         | Option | Value |
         | --- | --- |
         | 3 Layer CNN | `DEEP_CONVOLUTIONAL_NETWORK_SHALLOW` |
         | 5 Layer CNN | `DEEP_CONVOLUTIONAL_NETWORK` |

# Race type

   For more detail, please read: [Understand Sensors Enabling Racing Types Supported by AWS DeepRacer](https://docs.aws.amazon.com/deepracer/latest/developerguide/deepracer-choose-race-type.html)

   **All values in this file should be enclosed by double quotes regardless of the data type**

   * `<minio_bucket_path>/custom_files/training_params.yaml`

      ```
      ---
      ...
      RACE_TYPE: "TIME_TRIAL"
      ...
      ```
      
      1. `RACE_TYPE`

         | Option | Value |
         | --- | --- |
         | Time trial | `TIME_TRIAL` |
         | Object avoidance | `OBJECT_AVOIDANCE` |
         | Head-to-head racing | `HEAD_TO_HEAD_RACING` |

      1. For Object avoidance, add these keys manually

         | Key | Description | Possible values |
         | --- | --- | --- |
         | `NUMBER_OF_OBSTACLES` | Number of objects on a track | `int`<br/>from 1 to 6 |
         | `OBSTACLE_TYPE` | Object Type (Only support box now) | `BOX` |
         | `RANDOMIZE_OBSTACLE_LOCATIONS` | Obstacle location (Fixed or Random) | `true` (Random) or `false` (Fixed) |

      1. For Head-to-head racing, add these keys manually

         | Key | Description | Possible values |
         | --- | --- | --- |
         | `NUMBER_OF_BOT_CARS` | number of bot vehicle(s) | `int`<br/>from 1 to 4 |
         | `BOT_CAR_SPEED` | speed for bot vehicles | `number`<br/>between 0.1 and 4 |
         | `IS_LANE_CHANGE` | Enable lane changes for bot vehicle | `true` or `false` |
         | `UPPER_LANE_CHANGE_TIME` | maximum time interval for each bot to randomly change lanes | `int`<br/>from 2 to 5 |
         | `LOWER_LANE_CHANGE_TIME` | minimum time interval for each bot to randomly change lanes | `int`<br/>from 1 to 4 |