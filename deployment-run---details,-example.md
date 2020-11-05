# prerequisites

# deployment order:
- Preparation of KeyPairs for accessing EC2 deployed instance  
>   found id_rsa key of current user: ${USER}, making fingerprint  
>     Checking if current user: ${USER} fingerprint exists in AWS EC2  
>       Current user key doesn't exists in AWS EC2  
>         Importing...  

- choosing the newest own AMI, and it's availability

- Checking if appropriate role (${AWS_NAMES_PREFIX}-RW_S3toEC2_role) for EC2 instances exists
  - if doesn't exist - create

- Checking if appropriate policy (${AWS_NAMES_PREFIX}-RW_S3toEC2_policy) for EC2 instances exists
  - if doesn't exist - create
  - attaching created/existed policy to created/existed role

- Checking if appropriate instance profile (${AWS_NAMES_PREFIX}-RW_S3toEC2_instance_profile) exists
  - if doesn't exist - create
  - adding created/existed role to created/existed instance profile

- Creating/checking S3 buckets:
  - applying bucket policy (SecureTransport) for ${AWS_NAMES_PREFIX}-housekeeping:
  - checking encryption of a bucket and applying if needed
- 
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