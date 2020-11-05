$ ./aws_deploy -o var_deploy  
15:58:22 aws_deploy [${HOSTNAME}  7.0.0] 2 DEBG: Checking if needed tools exists: ip, grepcidr, ifconfig  
15:58:22 aws_deploy [${HOSTNAME}  7.0.0] 2 DEBG: You are currently connected from VPN: ###.###.###.###  
15:58:23 aws_deploy [${HOSTNAME}  7.0.0] 2 DEBG: [ config calls (in line: 206) config_extra ]  
15:58:23 aws_deploy [${HOSTNAME}  7.0.0] 2 DEBG: [ config calls (in line: 210) config_aws ]  
15:58:23 aws_deploy [${HOSTNAME}  7.0.0] 2 DEBG: [ aws_deploy calls (in line: 20) config ]  
15:58:23 EXECUTE: [ ./aws_deploy -o var_deploy  ]  
15:58:32 aws_deploy [${HOSTNAME}  7.0.0] 2 INFO:  
15:58:32 aws_deploy [${HOSTNAME}  7.0.0] 2 INFO: Preparation of KeyPairs for accessing EC2 deployed instance  
15:58:32 aws_deploy [${HOSTNAME}  7.0.0] 2 INFO:   I found id_rsa key of current user: ${USER}, making fingerprint  
15:58:32 aws_deploy [${HOSTNAME}  7.0.0] 2 INFO:     Checking if current user: ${USER} fingerprint exists in AWS EC2  
15:58:32 aws_deploy [${HOSTNAME}  7.0.0] 2 WARN:       Current user key doesn't exists in AWS EC2  
15:58:32 aws_deploy [${HOSTNAME}  7.0.0] 2 INFO:         Importing...  
15:58:33 aws_deploy [${HOSTNAME}  7.0.0] 2 INFO:           Imported key: key-################  
15:58:34 aws_deploy [${HOSTNAME}  7.0.0] 2 INFO:  
15:58:34 aws_deploy [${HOSTNAME}  7.0.0] 2 INFO: Trying to figure it out the newest AMI:  
15:58:34 aws_deploy [${HOSTNAME}  7.0.0] 2 INFO:   The latest one seems to be this one: ami-################  
15:58:34 aws_deploy [${HOSTNAME}  7.0.0] 2 INFO:     And it is available...  
15:58:34 aws_deploy [${HOSTNAME}  7.0.0] 2 INFO:  
15:58:34 aws_deploy [${HOSTNAME}  7.0.0] 2 INFO: Checking if appropriate role (${AWS_NAMES_PREFIX}-RW_S3toEC2_role) for EC2 instances exists  
15:58:34 aws_deploy [${HOSTNAME}  7.0.0] 2 WARN:   Role ${AWS_NAMES_PREFIX}-RW_S3toEC2_role doesn't exist  
15:58:34 aws_deploy [${HOSTNAME}  7.0.0] 2 INFO:     Creating role: ${AWS_NAMES_PREFIX}-RW_S3toEC2_role  
15:58:35 aws_deploy [${HOSTNAME}  7.0.0] 2 INFO:       Role ${AWS_NAMES_PREFIX}-RW_S3toEC2_role with permissions boundary ARN: ${PERMISSIONS_BOUNDARY_ARN} has just been created  
15:58:36 aws_deploy [${HOSTNAME}  7.0.0] 2 INFO:  
15:58:36 aws_deploy [${HOSTNAME}  7.0.0] 2 INFO: Checking if appropriate policy (${AWS_NAMES_PREFIX}-RW_S3toEC2_policy) for EC2 instances exists  
15:58:36 aws_deploy [${HOSTNAME}  7.0.0] 2 WARN:   Policy ${AWS_NAMES_PREFIX}-RW_S3toEC2_policy doesn't exist  
15:58:36 aws_deploy [${HOSTNAME}  7.0.0] 2 INFO:     Creating policy: ${AWS_NAMES_PREFIX}-RW_S3toEC2_policy  
15:58:37 aws_deploy [${HOSTNAME}  7.0.0] 2 INFO:       Policy ${AWS_NAMES_PREFIX}-RW_S3toEC2_policy created properly  
15:58:37 aws_deploy [${HOSTNAME}  7.0.0] 2 INFO:     Attaching policy: ${AWS_NAMES_PREFIX}-RW_S3toEC2_policy to role: ${AWS_NAMES_PREFIX}-RW_S3toEC2_role  
15:58:39 aws_deploy [${HOSTNAME}  7.0.0] 2 INFO:       Policy: ${AWS_NAMES_PREFIX}-RW_S3toEC2_policy attached properly to role: ${AWS_NAMES_PREFIX}-RW_S3toEC2_role  
15:58:39 aws_deploy [${HOSTNAME}  7.0.0] 2 INFO:  
15:58:39 aws_deploy [${HOSTNAME}  7.0.0] 2 INFO: Checking if appropriate instance profile (${AWS_NAMES_PREFIX}-RW_S3toEC2_instance_profile) exists  
15:58:39 aws_deploy [${HOSTNAME}  7.0.0] 2 WARN:   Instance profile ${AWS_NAMES_PREFIX}-RW_S3toEC2_instance_profile doesn't exist  
15:58:39 aws_deploy [${HOSTNAME}  7.0.0] 2 INFO:     Creating instance profile ${AWS_NAMES_PREFIX}-RW_S3toEC2_instance_profile  
15:58:41 aws_deploy [${HOSTNAME}  7.0.0] 2 INFO:       Instance profile ${AWS_NAMES_PREFIX}-RW_S3toEC2_instance_profile has just been created  
15:58:41 aws_deploy [${HOSTNAME}  7.0.0] 2 INFO:     Adding role ${AWS_NAMES_PREFIX}-RW_S3toEC2_role to instance profile ${AWS_NAMES_PREFIX}-RW_S3toEC2_instance_profile  
15:58:42 aws_deploy [${HOSTNAME}  7.0.0] 2 INFO:       Role ${AWS_NAMES_PREFIX}-RW_S3toEC2_role has been added successfully to instance profile: ${AWS_NAMES_PREFIX}-RW_S3toEC2_instance_profile  
15:58:42 aws_deploy [${HOSTNAME}  7.0.0] 2 INFO:  
15:58:42 aws_deploy [${HOSTNAME}  7.0.0] 2 INFO: S3 buckets (3 buckets)  
15:58:42 aws_deploy [${HOSTNAME}  7.0.0] 2 INFO:   S3 bucket: ${AWS_NAMES_PREFIX}-housekeeping exists  
15:58:42 aws_deploy [${HOSTNAME}  7.0.0] 2 INFO:       applying bucket policy (SecureTransport) for ${AWS_NAMES_PREFIX}-housekeeping:  
15:58:43 aws_deploy [${HOSTNAME}  7.0.0] 2 INFO:         S3 bucket policy has just been applied  
15:58:43 aws_deploy [${HOSTNAME}  7.0.0] 2 INFO:       checking encryption of a bucket ${AWS_NAMES_PREFIX}-housekeeping:  
15:58:44 aws_deploy [${HOSTNAME}  7.0.0] 2 INFO:         S3 bucket: ${AWS_NAMES_PREFIX}-housekeeping encryption is already enabled  
15:58:45 aws_deploy [${HOSTNAME}  7.0.0] 2 INFO:   S3 bucket: ${AWS_NAMES_PREFIX}-reports exists  
15:58:45 aws_deploy [${HOSTNAME}  7.0.0] 2 INFO:       applying bucket policy (SecureTransport) for ${AWS_NAMES_PREFIX}-reports:  
15:58:46 aws_deploy [${HOSTNAME}  7.0.0] 2 INFO:         S3 bucket policy has just been applied  
15:58:46 aws_deploy [${HOSTNAME}  7.0.0] 2 INFO:       checking encryption of a bucket ${AWS_NAMES_PREFIX}-reports:  
15:58:47 aws_deploy [${HOSTNAME}  7.0.0] 2 INFO:         S3 bucket: ${AWS_NAMES_PREFIX}-reports encryption is already enabled  
15:58:50 aws_deploy [${HOSTNAME}  7.0.0] 2 INFO:  
15:58:50 aws_deploy [${HOSTNAME}  7.0.0] 2 INFO: Checking if default security group from src ###.###.###.### exists  
15:58:50 aws_deploy [${HOSTNAME}  7.0.0] 2 INFO:   Creating default security group for new instance  
15:58:52 aws_deploy [${HOSTNAME}  7.0.0] 2 INFO:     Default security group: sg-################# has been created properly  
15:58:52 aws_deploy [${HOSTNAME}  7.0.0] 2 INFO:  
15:58:52 aws_deploy [${HOSTNAME}  7.0.0] 2 INFO: Creating new instance based on AMI: ami-################# and instance_type t3.small in sg-################# security group ID  
15:58:52 aws_deploy [${HOSTNAME}  7.0.0] PROGRS: [▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊] 100%  
15:59:10 aws_deploy [${HOSTNAME}  7.0.0] 2 INFO:   Instance: i-################# with IP: ###.###.###.### has just been created  
15:59:10 aws_deploy [${HOSTNAME}  7.0.0] 2 INFO:     Checking if ###.###.###.### may log in by ssh to instance: i-#################  
15:59:11 aws_deploy [${HOSTNAME}  7.0.0] 2 INFO:       Adding current source IP address: ###.###.###.### to allow ssh to i-#################  
15:59:12 aws_deploy [${HOSTNAME}  7.0.0] 2 INFO:         Adding current source IP address: ###.###.###.### succeeded  
15:59:14 aws_deploy [${HOSTNAME}  7.0.0] 2 INFO:       Exporting details about security_group: sg-#################  
15:59:15 aws_deploy [${HOSTNAME}  7.0.0] 2 INFO: Associating EC2 instance: i-################# to instance profile: ${AWS_NAMES_PREFIX}-RW_S3toEC2_instance_profile  
15:59:16 aws_deploy [${HOSTNAME}  7.0.0] 2 INFO:   EC2 instance: i-################# associated properly to instance-profile: ${AWS_NAMES_PREFIX}-RW_S3toEC2_instance_profile  
15:59:16 aws_deploy [${HOSTNAME}  7.0.0] 2 INFO:     Checking if instance: i-################# is already up...  
15:59:16 aws_deploy [${HOSTNAME}  7.0.0] PROGRS: [▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊] 100%  
15:59:16 aws_deploy [${HOSTNAME}  7.0.0] PROGRS: [▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊] 100%  
16:00:23 aws_deploy [${HOSTNAME}  7.0.0] 2 INFO:       Instance i-################# is up  
16:00:25 aws_deploy [${HOSTNAME}  7.0.0] 2 INFO:  
16:00:25 aws_deploy [${HOSTNAME}  7.0.0] 2 INFO: Deployment of AWS instance i-################# (IP: ###.###.###.###) took 19.5745 [s]  
16:00:25 aws_deploy [${HOSTNAME}  7.0.0] 2 INFO:   Instance i-################# is ready after 73.4108 [s]  
16:00:25 aws_deploy [${HOSTNAME}  7.0.0] 2 INFO: Archiving all logs and tmp files into: /home/${USER}/aws_deploy_2020.11.05-15.58.22.tar.xz  
16:00:25 aws_deploy [${HOSTNAME}  7.0.0] 2 INFO:   All tmp and log files has just been archived in: /home/${USER}/var_deploy  