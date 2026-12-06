# cloud-detections

Detection rules for AWS, written in Sigma format.

## Rules

/ rule / detects / ATT&CK / Tested /
/ ---- / -------/ ------- / ------ /
/ `aws/root_console_login.yml` / Root user signing in to the console / T1078.004 / – /
| `aws/cloudtrail_tampering.yml` | Trail stopped, deleted or modified | T1562.008 | Real StopLogging event (`tests/aws/`) |

- `rules/aws/root_console_login.yml`: root account console login

## To do

- CloudTrail logging stopped or deleted
- S3 bucket made public
- IAM user created outside of the usual process
- GuardDuty disabled
- map rules to MITRE ATT&CK
