# For the first time

## Step 1: run exe file
Run the exe file in command line. The configuration file `config.ini` will be generated in the directory where the exe file is located.

The default content of the configuration file is as follows:
```
[log]

file =

[key]

UserKey =
```

## Step 2: Add Key
Contact me to get Key. Then paste after `UserKey =`

# Normal use
There are two ways to run this program. The second way has higher priority.
1. Add the absolute path of the log file after `file =` in `config.ini`, then run the exe file. Its advantage is that you do not need to specify the log path each time you run it, and it is recommended to use it when debugging.

2. Add the absolute path of the log after the exe file in the console, and then run it. For details, see the optional parameter `-h`.

# For debugging
The following extra configurations are not included in the default configuration:
```
[log]

# DEBUG
# INFO
# WARNING
# ERROR
# CRITICAL
log_level = WARNING

# 0
# 1
save_log_to_file = 0

[debug_feature]

# 0
# 1
dynamic_load = 0

# 0
# 1
debug_mode = 0
```
If there is no special configuration, the program runs according to the above configuration.

If you want to adjust log printing, set `log_level` to your desired level, eg: DEBUG, INFO, WARNING, ERROR, CRITICAL.

If you want to save the program log to the computer, set `save log_to_file` to `1`, the program log file will be saved in the directory where the log is to be analyzed, and the log will still be printed to the console.

If the current analysis does not have the part you want, please set `dynamic_load` to `1`, `extern.py` will be in the directory where exe file is located. You can deeply customize the log you want to analyze through extern.py . Please refer to [How-to-customize](https://github.com/SilenceFall12138/log_too_for_qcom/wiki/How-to-customize) for more information.

If you are debugging extern.py, please set `debug_mode` and `dynamic_load` to `1`. The program will only run your code, which will make it easier for you to debug.