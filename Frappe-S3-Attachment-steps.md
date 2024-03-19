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



