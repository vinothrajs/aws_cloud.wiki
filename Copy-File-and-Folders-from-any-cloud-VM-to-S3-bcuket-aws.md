

Problem Statement 
Despite working with commands of AWS CLI, I was not able to access the external AWS S3 bucket. 

### Prerequisites 

### To implement the functionality below are the prerequisites:

Install AWS CLI in the machine from where you want to transfer data. 

## Linux - Installing, updating, and uninstalling the AWS CLI version 2 on Linux - AWS Command Line Interface (amazon.com)
https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html

## Configure IAM ROLE for Ec2 instance to access S3 bucket
Access Key ID, Secret Access Key, and region name of the AWS S3 bucket.

### Configure AWS 

sudo /usr/local/bin/aws configure

AWS Access Key ID [****************PYGA]: [AccessKeyID]

AWS Secret Access Key [****************Adly]: [SecretAccessKey]

Default region name [regionname]: [Your Region Name]

Default output format [JSON]: JSON 



### Test AWS S3 bucket connection 

sudo /usr/local/bin/aws s3 ls [yourawsbucketname] --region [awsregionname] 


### Upload using cp command for specific files 
udo /usr/local/bin/aws s3 cp /home/sourcedirectorypath/test.txt s3://[yourawsbucketname]/[targetdirectoryname]/ 

### Output 

upload: ./test.txt to s3://[yourawsbucketname]/[targetdirectoryname]//test.txt 



### Upload using sync command for a complete directory 

sudo /usr/local/bin/aws s3 sync /home/sourcedirectorypath /testfolder s3:// ://[yourawsbucketname]/[targetdirectoryname]/ 

Output 

upload: ./test.txt to s3:// ://[yourawsbucketname]/[targetdirectoryname]/test.txt