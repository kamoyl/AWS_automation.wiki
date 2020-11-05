# prerequisites
- linux shell (BASH)
- AWS CLI v2
- slack account (not mandatory, but helpful) with ${SLACK_WEB_HOOK} and ${SLACK_TOKEN} to access a channel
- all mentioned in that wiki shell variables like: ${AWS_NAMES_PREFIX}
- own AMI (it is not mandatory, but it simplifies a bit)

# deployment order:
- checking access to AWS environment
- Preparation of KeyPairs for accessing EC2 deployed instance  
  - looking for id_rsa key of current user: ${USER}, making fingerprint  
  - Checking if current user: ${USER} fingerprint exists in AWS and if doesn't then importing 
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
- Checking if default security group from src (deployment src IP) exists
  - creating if not yet exists
- Creating new instance based on AMI: ami-################# and instance_type t3.small in sg-################# security group ID
  - Adding current source IP address to allow ssh to instance  
- Associating EC2 instance: i-################# to instance profile: ${AWS_NAMES_PREFIX}-RW_S3toEC2_instance_profile  
- Checking if instance: i-################# is already up...  
- running code if needed (for example deploy THIS actual code to the instance)

Instance created in such way is already prepared to mimic the same whole process from inside of that instance (all permissions are already assigned)