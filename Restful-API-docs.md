<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Create a domain](#create-a-domain)
  - [Create a domain using a subdomain at the default domain](#create-a-domain-using-a-subdomain-at-the-default-domain)
  - [Create a domain name team using own domain](#create-a-domain-name-team-using-own-domain)
  - [Response example](#response-example)
- [Create a domain](#create-a-domain-1)
  - [Create a domain using a subdomain at the default domain](#create-a-domain-using-a-subdomain-at-the-default-domain-1)
  - [Create a domain name team using own domain](#create-a-domain-name-team-using-own-domain-1)
  - [Response example](#response-example-1)
- [Login](#login)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Create a domain

When creating a domain it checks for a dot in domain_name parameter. If there is a dot, it creates a separate doman. If there is no a dot, it creates a subdomain of the main system domain.

E.g. `"domain_name":"test01",` will create `text01.enli01.tk` domain.

E.g. `"domain_name":"text01.enli01.tk",` will create `text01.enli01.tk` domain.

E.g. `"domain_name":"test01.com",` will create `text01.com` domain.


## Create a domain using a subdomain at the default domain

```
curl -kX POST https://enli01.tk:444/signup -H 'Content-Type:application/json' -d '
{
    "team":{
        "domain_name":"test01",
        "email":"gruzua@gmail.com",
        "password":"12341234",
        "username":"gruzua"
    }
}'
```

## Create a domain name team using own domain

```
curl -kX POST https://enli01.tk:444/signup -H 'Content-Type:application/json' -d '
{
    "team":{
        "domain_name":"test8.com",
        "email":"gruzua@gmail.com",
        "password":"12341234",
        "username":"gruzua"
    }
}'
```

## Response example
```json
{
  "domain_name": "test08.com",
  "domain_enabled": "true",
  "domain_description": "Created via api at 2017-05-17 14:30:10",
  "domain_uuid": "54cd6070-3b0d-11e7-bf5a-4be762d404ce",
  "message": "Team created. Login using username <b>gruzua</b>, domain name <b>test08.com</b> and password <b>12341234</b>",
  "admin_user": {
    "username": "gruzua",
    "user_enabled": "true",
    "add_user": "admin",
    "add_date": "2017-05-17 14:30:10",
    "user_uuid": "54ce8460-3b0d-11e7-8738-a1191cdaea1b",
    "contact": {
      "contact_type": "user",
      "contact_nickname": "gruzua@gmail.com",
      "contact_uuid": "54cdc4b0-3b0d-11e7-888f-c38f274a1cd2",
      "contact_email": {
        "email_primary": 1,
        "email_address": "gruzua@gmail.com",
        "contact_email_uuid": "54ce1c30-3b0d-11e7-8f5b-d30c8be8c26e"
      }
    }
  }
}
```



# Create a domain

When creating a domain it checks for a dot in domain_name parameter. If there is a dot, it creates a separate doman. If there is no a dot, it creates a subdomain of the main system domain.

E.g. `"domain_name":"test01",` will create `text01.enli01.tk` domain.

E.g. `"domain_name":"text01.enli01.tk",` will create `text01.enli01.tk` domain.

E.g. `"domain_name":"test01.com",` will create `text01.com` domain.


## Create a domain using a subdomain at the default domain

```
curl -kX POST https://enli01.tk:444/signup -H 'Content-Type:application/json' -d '
{
    "team":{
        "domain_name":"test01",
        "email":"gruzua@gmail.com",
        "password":"12341234",
        "username":"gruzua"
    }
}'
```

## Create a domain name team using own domain

```
curl -kX POST https://enli01.tk:444/signup -H 'Content-Type:application/json' -d '
{
    "team":{
        "domain_name":"test8.com",
        "email":"gruzua@gmail.com",
        "password":"12341234",
        "username":"gruzua"
    }
}'
```

## Response example
```json
{
  "domain_name": "test08.com",
  "domain_enabled": "true",
  "domain_description": "Created via api at 2017-05-17 14:30:10",
  "domain_uuid": "54cd6070-3b0d-11e7-bf5a-4be762d404ce",
  "message": "Team created. Login using username <b>gruzua</b>, domain name <b>test08.com</b> and password <b>12341234</b>",
  "admin_user": {
    "username": "gruzua",
    "user_enabled": "true",
    "add_user": "admin",
    "add_date": "2017-05-17 14:30:10",
    "user_uuid": "54ce8460-3b0d-11e7-8738-a1191cdaea1b",
    "contact": {
      "contact_type": "user",
      "contact_nickname": "gruzua@gmail.com",
      "contact_uuid": "54cdc4b0-3b0d-11e7-888f-c38f274a1cd2",
      "contact_email": {
        "email_primary": 1,
        "email_address": "gruzua@gmail.com",
        "contact_email_uuid": "54ce1c30-3b0d-11e7-8f5b-d30c8be8c26e"
      }
    }
  }
}
```



# Login

```
curl -kX POST https://enli01.tk:444/login -H 'Content-Type:application/json' -d '
{
    "username":"gruzua",
    "password":"12341234",
    "domain_name":"test01.enli01.tk"
}'

```

Login will return 2 tokens: *access token* and *refresh token*.

curl -kX POST https://enli01.tk:444/extension  -H 'Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJSUzI1NiIsImp0aSI6IjIzZTZhZGExM2FhYzM2YTVkNmQxZWM1MDY5YTM3MGYxOGU3MzdjMDhmOGFmN2FiMzI5MGI0N2I2NGI1YzU4Mjg2MTMxNWUyMTNiNzcwMTBmIn0.eyJhdWQiOiIyIiwianRpIjoiMjNlNmFkYTEzYWFjMzZhNWQ2ZDFlYzUwNjlhMzcwZjE4ZTczN2MwOGY4YWY3YWIzMjkwYjQ3YjY0YjVjNTgyODYxMzE1ZTIxM2I3NzAxMGYiLCJpYXQiOjE0OTQ2Mzk3MTcsIm5iZiI6MTQ5NDYzOTcxNywiZXhwIjoxNDk0NjQwMzE3LCJzdWIiOiI1MjEzMTEwMC0zNzdkLTExZTctYTdmZS1mN2JjZTJlNDIyM2EiLCJzY29wZXMiOltdfQ.qiA48iJtZzLtIzLVMzp57Ac8g-ZJd0uGpL4fiShVSbVwRnVn2c6oVqdIR599gRuuMLjqRi6RIDcOSh_8lBwCP-8uSOmjsU-IHaPdUnXdfXKmA8CMWdWroPBVsgY4kF0sCRpY6X_lvrJ1YOufaPTzmKiEli6fgYTGxxLuUWG4X4ReG3bJc5CbCIAUQnp38pke_IHcLwJ1RFVIKSUIdM3bwBR1iNd1TcnfVTW7p1TCXKy44xAuARL_htHGIwYbBQcS3mHMGGKdIW3l0Ou2pXjMbJUFRVIYioOteMerP-51GWDhzuQkZjKMneDd4mDqg8-ZnvGkmMC6CJ_HHcfO97Ct9R2E1Y3smEdnaOP9FHklj4nY33Si2BJVYWYASBgS2igIQdQ9GitE4FxFtVRSsrpQ4YFTtx4xtiAxBpJOv-9t-ixRFZBC22jyJVuU93MNf1iLIkWG5vtKeW7o7gAsnpHxTVqLCEYvfVan5aHg_ks-nGU-N5GgCOUR4bD6LGOpVEseOJL6f7r53ONP9-Fa4O9n0E2ZCq3oqhm9Vkl6pRegimsPa7O5HIadVYeiXZlqhyKVeMDGY10A4hr5njh8QyI3J-mBZdaUU55jVUh04ojcrTrSYu-Kj7-M2g0EsQRhNtigfRx3OegUmmvUXSG1iQ-XnOpovEUOYFU53kxfCTeThqc\
Content-Type:application/json' -d '
{
"extension":{
    "extension":"100",
    "password":"100"
}
}'

