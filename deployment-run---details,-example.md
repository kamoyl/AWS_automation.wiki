$ ./aws_deploy -o var_deploy  
DEBG: Checking if needed tools exists: ip, grepcidr, ifconfig  
DEBG: You are currently connected from VPN: ###.###.###.###  
DEBG: [ config calls (in line: 206) config_extra ]  
DEBG: [ config calls (in line: 210) config_aws ]  
DEBG: [ aws_deploy calls (in line: 20) config ]  
EXECUTE: [ ./aws_deploy -o var_deploy  ]  
INFO: Preparation of KeyPairs for accessing EC2 deployed instance  
INFO:   I found id_rsa key of current user: ${USER}, making fingerprint  
INFO:     Checking if current user: ${USER} fingerprint exists in AWS EC2  
WARN:       Current user key doesn't exists in AWS EC2  
INFO:         Importing...  
INFO:           Imported key: key-################  
INFO:  
INFO: Trying to figure it out the newest AMI:  
INFO:   The latest one seems to be this one: ami-################  
INFO:     And it is available...  
INFO:  
INFO: Checking if appropriate role (${AWS_NAMES_PREFIX}-RW_S3toEC2_role) for EC2 instances exists  
WARN:   Role ${AWS_NAMES_PREFIX}-RW_S3toEC2_role doesn't exist  
INFO:     Creating role: ${AWS_NAMES_PREFIX}-RW_S3toEC2_role  
INFO:       Role ${AWS_NAMES_PREFIX}-RW_S3toEC2_role with permissions boundary ARN: ${PERMISSIONS_BOUNDARY_ARN} has just been created  
INFO: Checking if appropriate policy (${AWS_NAMES_PREFIX}-RW_S3toEC2_policy) for EC2 instances exists  
WARN:   Policy ${AWS_NAMES_PREFIX}-RW_S3toEC2_policy doesn't exist  
INFO:     Creating policy: ${AWS_NAMES_PREFIX}-RW_S3toEC2_policy  
INFO:       Policy ${AWS_NAMES_PREFIX}-RW_S3toEC2_policy created properly  
INFO:     Attaching policy: ${AWS_NAMES_PREFIX}-RW_S3toEC2_policy to role: ${AWS_NAMES_PREFIX}-RW_S3toEC2_role  
INFO:       Policy: ${AWS_NAMES_PREFIX}-RW_S3toEC2_policy attached properly to role: ${AWS_NAMES_PREFIX}-RW_S3toEC2_role  
INFO: Checking if appropriate instance profile (${AWS_NAMES_PREFIX}-RW_S3toEC2_instance_profile) exists  
WARN:   Instance profile ${AWS_NAMES_PREFIX}-RW_S3toEC2_instance_profile doesn't exist  
INFO:     Creating instance profile ${AWS_NAMES_PREFIX}-RW_S3toEC2_instance_profile  
INFO:       Instance profile ${AWS_NAMES_PREFIX}-RW_S3toEC2_instance_profile has just been created  
INFO:     Adding role ${AWS_NAMES_PREFIX}-RW_S3toEC2_role to instance profile ${AWS_NAMES_PREFIX}-RW_S3toEC2_instance_profile  
INFO:       Role ${AWS_NAMES_PREFIX}-RW_S3toEC2_role has been added successfully to instance profile: ${AWS_NAMES_PREFIX}-RW_S3toEC2_instance_profile  
INFO: S3 buckets (3 buckets)  
INFO:   S3 bucket: ${AWS_NAMES_PREFIX}-housekeeping exists  
INFO:       applying bucket policy (SecureTransport) for ${AWS_NAMES_PREFIX}-housekeeping:  
INFO:         S3 bucket policy has just been applied  
INFO:       checking encryption of a bucket ${AWS_NAMES_PREFIX}-housekeeping:  
INFO:         S3 bucket: ${AWS_NAMES_PREFIX}-housekeeping encryption is already enabled  
INFO:   S3 bucket: ${AWS_NAMES_PREFIX}-reports exists  
INFO:       applying bucket policy (SecureTransport) for ${AWS_NAMES_PREFIX}-reports:  
INFO:         S3 bucket policy has just been applied  
INFO:       checking encryption of a bucket ${AWS_NAMES_PREFIX}-reports:  
INFO:         S3 bucket: ${AWS_NAMES_PREFIX}-reports encryption is already enabled  
INFO: Checking if default security group from src ###.###.###.### exists  
INFO:   Creating default security group for new instance  
INFO:     Default security group: sg-################# has been created properly  
INFO: Creating new instance based on AMI: ami-################# and instance_type t3.small in sg-################# security group ID  
PROGRS: [▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊] 100%  
INFO:   Instance: i-################# with IP: ###.###.###.### has just been created  
INFO:     Checking if ###.###.###.### may log in by ssh to instance: i-#################  
INFO:       Adding current source IP address: ###.###.###.### to allow ssh to i-#################  
INFO:         Adding current source IP address: ###.###.###.### succeeded  
INFO:       Exporting details about security_group: sg-#################  
INFO: Associating EC2 instance: i-################# to instance profile: ${AWS_NAMES_PREFIX}-RW_S3toEC2_instance_profile  
INFO:   EC2 instance: i-################# associated properly to instance-profile: ${AWS_NAMES_PREFIX}-RW_S3toEC2_instance_profile  
INFO:     Checking if instance: i-################# is already up...  
PROGRS: [▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊▊] 100%  
INFO:       Instance i-################# is up  
INFO: Deployment of AWS instance i-################# (IP: ###.###.###.###) took 19.5745 [s]  
Instance i-################# is ready after 73.4108 [s]  
INFO: Archiving all logs and tmp files into: /home/${USER}/aws_deploy_2020.11.05-15.58.22.tar.xz  
INFO:   All tmp and log files has just been archived in: /home/${USER}/var_deploy  