## Steps to set-up python environment

1. Download zip file from Github repository

2. Open that folder in editor (ex. VS Code)

3. Open terminal in VS Code :

Create python virtual environment
```
$ virtualenv sp_api
```

Activate virtualenv
```
$ source sp_api/bin/activate
```

Install all requirements 
```
$ pip install -r requirements.txt
```

To create new endpoint file

`make_endpoint [-h] model_url`

- give full path of make_endpoint
- raw path of json file
```
$ /home/greycube/Downloads/python-amazon-sp-api-master/sp_api/bin/python /home/greycube/Downloads/python-amazon-sp-api-master/make_endpoint/make_endpoint https://raw.githubusercontent.com/amzn/selling-partner-api-models/main/models/fulfillment-inbound-api-model/fulfillmentInboundv2024-03-20.json
```
