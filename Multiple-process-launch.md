# Overview
Starting version 5 Report Portal Client supports multi-process launch enabled by default. The feature joins reporting from every Report Portal Client running on a single physical or virtual machine into one launch. The feature uses file system to synchronize.

# Configuration
These properties are responsible for the feature control in the `reportportal.properties` file. All of the are optional, so that means if a client doesn't find them it will use default values. The feature is enabled by default.

| Property name                       | Type    | Default value     | Description                                        |
|-------------------------------------|---------|-------------------|----------------------------------------------------|
| rp.client.join                      | Boolean | true              | Enable / Disable multi-process launch join mode    |
| rp.client.join.lock.file.name       | String  | reportportal.lock | A name of a main lock file, can be an absolute path. A client which managed to obtain that lock count itself as a primary launch process. It rewrites synchronization file with  its launch ID. |
| rp.client.join.sync.file.name       | String  | reportportal.sync | A name of a launch ID synchronization file, can be an absolute path. Each client waits for a lock on that file to get a launch ID (first line) and write its own ID to the end of the file. |
| rp.client.join.file.wait.timeout.ms | Integer | 60000             | A synchronization file wait timeout in milliseconds. |

# Implementation logic

