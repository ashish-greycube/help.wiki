on local server
```
bench get-app https://github.com/shridarpatil/frappe-attachments-s3
bench --site studio.greycube.in install-app frappe_s3_attachment
if required
source env/bin/activate
pip3 install python-magic -U
pip3 install botocore -U
pip3 install boto3 -U
```
create bucket first and then generate access key for user
also, put 2 public off at time of bucket creation

###[A] to get AWS Key/AWS Secret

1)https://aws.amazon.com/s3/
 
go to security credentials
![image](https://github.com/ashish-greycube/help/assets/29812965/5dfb76db-e6c0-4a21-9a58-708254f4c6e7)
```
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "s3:*",
                "s3-object-lambda:*"
            ],
            "Resource": "*"
        }
    ]
}
```
![image](https://github.com/ashish-greycube/help/assets/29812965/755a2d5d-85b5-4b4d-84b1-8ed4bfb614fc)
2) create access key
![image](https://github.com/ashish-greycube/help/assets/29812965/4bab5a01-d86a-4cc6-b68c-0a5551134017)
3) put keys in  S3 File Attachment
![image](https://github.com/ashish-greycube/help/assets/29812965/94d816b1-9774-441e-9998-e8579d753627)

###[B] get bucket and folder name
1) from services->storage-->s3 
![image](https://github.com/ashish-greycube/help/assets/29812965/1a52d19d-1536-416f-b017-a12a95515061)
2) create bucket : choose acl enabled and correct aws region
![image](https://github.com/ashish-greycube/help/assets/29812965/43fbd9d2-5b8f-4447-a62b-3c68b4188ad9)
3) unblock public access and first checkbox and click create bucket
![image](https://github.com/ashish-greycube/help/assets/29812965/21ad5fb5-17b3-4984-a36a-277296cc4666)
4) go inside bucket and click create folder (with defaults)
![image](https://github.com/ashish-greycube/help/assets/29812965/c48c49d9-1325-4a81-832d-27681c06c80c)
5) copy bucket name/region name to frappe s3
![image](https://github.com/ashish-greycube/help/assets/29812965/4d4fefd4-ec92-443b-9b51-a260462eafb6)
![image](https://github.com/ashish-greycube/help/assets/29812965/eed31d7a-4197-4118-83f7-47f58f44fa9a)

###[C] go to any doctype and attach file, it should get uploaded to s3 amazon


***
create bucket with name and  ACL is enabled
![image](https://github.com/ashish-greycube/help/assets/29812965/deb45a44-d3e6-4b2e-ba8d-d23f32533148)
create folder in bucket
![image](https://github.com/ashish-greycube/help/assets/29812965/18012bdc-81bd-4b77-9c38-266ac29d0da2)
create user ( go to service credentials)
![image](https://github.com/ashish-greycube/help/assets/29812965/593d22cc-9c6e-41c6-8e21-a554d48e3af0)
attach policy to user "amazon s3 full access"
![image](https://github.com/ashish-greycube/help/assets/29812965/d3bc1a05-cca1-44c0-b956-9cfd611e3462)
copy user's arn : arn:aws:iam::xx:user/signum_user1
![image](https://github.com/ashish-greycube/help/assets/29812965/a6a6e3d1-29a8-4bff-bfc4-2414bbba26d4)
go to bucket permissions, ublock first 2
![image](https://github.com/ashish-greycube/help/assets/29812965/9ffa974c-3927-4038-b6e0-ad61459a6851)
edit bucket policy
```
{
	"Version": "2012-10-17",
	"Statement": [
		{
			"Sid": "AddCannedAcl",
			"Effect": "Allow",
			"Principal": {
				"AWS": "arn:aws:iam::XX:user/signum_user1"
			},
			"Action": [
				"s3:PutObject",
				"s3:PutObjectAcl"
			],
			"Resource": "arn:aws:s3:::testme1/*",
			"Condition": {
				"StringEquals": {
					"s3:x-amz-acl": "public-read"
				}
			}
		}
	]
}
```
create access key for the user -- select Application running outside AWS
![image](https://github.com/ashish-greycube/help/assets/29812965/d77ab77f-c810-4244-87f7-e3df5dbea8e1)







