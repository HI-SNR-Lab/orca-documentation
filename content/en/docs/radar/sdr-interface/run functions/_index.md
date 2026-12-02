---
title: Run Functions
description: Explanation of usage of the different run.py options
weight: 30
---

# run.py
This is the basic default run function. Given a one config file, it will send out a chirp using the information from that file.

To run it, type the following:

`python run.py config/config_file.yaml`

# run_forloop.py
This run function will use a for loop to run multiple chirps in a row with different frequencies. This is to make it easier because you won't need to manually edit each config file. The first given config file should be the starting frequency, the second value should be the ending frequency, and the third value is the step amount in between each frequency. The ending frequency and the step amount need to be typed in standard notation. For example, instead of 400e6, you would have to type 400000000. 

To run it, type the following:

`python run_forloop.py config/config_file.yaml [end_freq] [step]`

# run3.py
This run function will take 3 config files and run them one after another. This is to make it easier so you don't need to re-enter the command each time. 

To run it, type the following:

`python run3.py config/config_file1.yaml config/config_file2.yaml config/config_file3.yaml`

