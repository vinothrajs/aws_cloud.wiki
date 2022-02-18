[EC2 to S3 copy ](https://www.middlewareinventory.com/blog/ec2-s3-copy)

# Configure IAM ROLE for Ec2 instance to access S3 bucket

# Attach IAM ROLE to Ec3 instance 


# To List the S3 Bucket 
aws s3 ls s3://s3bucketname

# To copy the files from EC2 to S3
aws s3 cp /home/ubuntu/Readme.txt s3://s3bucketname

# To copy the files from S3 to EC2
aws s3 cp s3://s3bucketname <Fully Qualified Local filename/Directory>

# To copy the folder from S3 to EC2
aws s3 sync /mnt/demo/ s3://s3bucketname/Peanut_2samples/bam/1FDSW