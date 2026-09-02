# Description
Developed point-to-point control strategy for following paths in straight lines. This is necessary due to past failures with more complex algorithms that failed to execute path following accurately.

# Contributions
- Optimize complex paths into a list of straight lines that approximate the initial path for better path following.
- Point-to-point path follower to follow sequence of straight lines.

# Topics
## Subscriptions
| Topic Name | Message Type | Description |
|------------|--------------|-------------|
| `path`     | `Path`       | Path to follow. |

## Publishers
| Topic Name | Message Type | Description |
|------------|--------------|-------------|
| `cmd_vel`  | `Twist`      | Desired linear (m/s) and angular (rad/s) velocities. |

# Results
A naive point-to-point control algorithm is implemented to follow paths in the lunar regolith. (Include benchmarking results and discussion of why error might exist if significant).