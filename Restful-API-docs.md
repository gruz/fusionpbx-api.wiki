<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Create a domain](#create-a-domain)
  - [Create a domain using a subdomain at the default domain](#create-a-domain-using-a-subdomain-at-the-default-domain)
  - [Create a domain name team using own domain](#create-a-domain-name-team-using-own-domain)
  - [Response example](#response-example)
- [Login and authentication](#login-and-authentication)
      - [Request example](#request-example)
      - [Response example](#response-example-1)
      - [Authenticated request example](#authenticated-request-example)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Create a domain

When creating a domain it checks for a dot in domain_name parameter. If there is a dot, it creates a separate doman. If there is no a dot, it creates a subdomain of the main system domain.

E.g. `"domain_name":"test01",` will create `text01.enli01.tk` domain.

E.g. `"domain_name":"text01.enli01.tk",` will create `text01.enli01.tk` domain.

E.g. `"domain_name":"test01.com",` will create `text01.com` domain.


## Create a domain using a subdomain at the default domain

```bash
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

```bash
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



# Login and authentication

Login will return 2 tokens: *Access token* and *Refresh token*.

*Access token* is returned as JSON, while *Refresh token* is written to cookie.

*Access token* is short-lived. *Refresh token* is used to get new *Access token* before it's expired.

To authenticate  *Access token* is sent in each request header like `Authorization: Bearer TOKEN`


#### Request example


```bash
curl -kX POST https://enli01.tk:444/login -b cookies.txt -c cookies.txt -D headers.txt -H 'Content-Type:application/json' -d '
{
    "username":"gruzua",
    "password":"12341234",
    "domain_name":"test01.enli01.tk"
}'

```


#### Response example

*Cookie part example:*

![Refresh token cookie example](refresh_token_in_cookie.png)

*JSON part example*

```JSON
{
  "access_token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJSUzI1NiIsImp0aSI6ImM5Yzk1YzEzZWVkZWNiMDUxY2QxYTBiYzk3YzE5NTc5MTU0MmY1NDUyMTI4YWM1MGMyY2NkYWU5MTRiZDNiODU2Nzg1Y2UwYjZiOTRlMzYxIn0.eyJhdWQiOiIyIiwianRpIjoiYzljOTVjMTNlZWRlY2IwNTFjZDFhMGJjOTdjMTk1NzkxNTQyZjU0NTIxMjhhYzUwYzJjY2RhZTkxNGJkM2I4NTY3ODVjZTBiNmI5NGUzNjEiLCJpYXQiOjE0OTUwMzQ3MDAsIm5iZiI6MTQ5NTAzNDcwMCwiZXhwIjoxNDk1MDM1MzAwLCJzdWIiOiI0NGY1YmQ1MC0zNzc4LTExZTctOGZlYy03NWVlMDUxMGVmZjQiLCJzY29wZXMiOltdfQ.KqepPr7ZLqJJ751gknBM13vScDwmfqdQKUa_IM_JUcKtCSWZCRMDeLwGMN0CIbnaNHx0RRzSxv6uanERQ4R8QiFOx51xTe9ZDP_AAb9yh0WXMBbU510uHe7jsSvFMM5lBiA4IM1fNTn4tSdzH6sa3lV-tCPT7V5Qi5cYrlzNgaZJZ7GySGKJspk4wB4HXh4eUfiasLL_c1A3SB6zWw4KrNSAafrBhh5TXb_Hbr-Gqm93wmzxyegqhgYkEvRMHnOxljE43yJzCy9UiUkidj_mfjtBHHLTB0qrgLWRybPC4cCNHNaHsiA6-QOLzjti0G2bMfPBdFc-iafPa_DFFgdGR5NsT3LM2Pvmu0nbJ3f-bw0uExkTqiiCL6DeHOBxDeC7h5YZa2O72oTafFFz5Gw14D6mQLrt3LBllUIILC6dxNv9YXlcKtWCPkRuYPOCYhFFxU3FvxMar9iXRjNkJWoAuMubFBBU3tN-uRQqyhjCj-PTErq1UdsMNkgpnZPl5v33oGKki5hFESeO8m4fh_7e8akDzwtw3P2r3nPsJnr0BpBjbsfTz19ItAY0K57fxxmkGGajYhnO6-5AaVddjslWQrV_8c1ZDkgnbw1ZEKH0T89MGfQ2NRmmxZ20BD2AbNHuE2qeJqTBdy6jzwAL_Tt3wTWKsNRASeNlviEei7TkvQs",
  "expires_in": 600,
  "user_uuid": "44f5bd50-3778-11e7-8fec-75ee0510eff4"
}
```

#### Authenticated request example

Let's request logged in user's information usin the access token.

```bash
curl -kX GET https://enli01.tk:444/user  -H 'Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJSUzI1NiIsImp0aSI6ImM5Yzk1YzEzZWVkZWNiMDUxY2QxYTBiYzk3YzE5NTc5MTU0MmY1NDUyMTI4YWM1MGMyY2NkYWU5MTRiZDNiODU2Nzg1Y2UwYjZiOTRlMzYxIn0.eyJhdWQiOiIyIiwianRpIjoiYzljOTVjMTNlZWRlY2IwNTFjZDFhMGJjOTdjMTk1NzkxNTQyZjU0NTIxMjhhYzUwYzJjY2RhZTkxNGJkM2I4NTY3ODVjZTBiNmI5NGUzNjEiLCJpYXQiOjE0OTUwMzQ3MDAsIm5iZiI6MTQ5NTAzNDcwMCwiZXhwIjoxNDk1MDM1MzAwLCJzdWIiOiI0NGY1YmQ1MC0zNzc4LTExZTctOGZlYy03NWVlMDUxMGVmZjQiLCJzY29wZXMiOltdfQ.KqepPr7ZLqJJ751gknBM13vScDwmfqdQKUa_IM_JUcKtCSWZCRMDeLwGMN0CIbnaNHx0RRzSxv6uanERQ4R8QiFOx51xTe9ZDP_AAb9yh0WXMBbU510uHe7jsSvFMM5lBiA4IM1fNTn4tSdzH6sa3lV-tCPT7V5Qi5cYrlzNgaZJZ7GySGKJspk4wB4HXh4eUfiasLL_c1A3SB6zWw4KrNSAafrBhh5TXb_Hbr-Gqm93wmzxyegqhgYkEvRMHnOxljE43yJzCy9UiUkidj_mfjtBHHLTB0qrgLWRybPC4cCNHNaHsiA6-QOLzjti0G2bMfPBdFc-iafPa_DFFgdGR5NsT3LM2Pvmu0nbJ3f-bw0uExkTqiiCL6DeHOBxDeC7h5YZa2O72oTafFFz5Gw14D6mQLrt3LBllUIILC6dxNv9YXlcKtWCPkRuYPOCYhFFxU3FvxMar9iXRjNkJWoAuMubFBBU3tN-uRQqyhjCj-PTErq1UdsMNkgpnZPl5v33oGKki5hFESeO8m4fh_7e8akDzwtw3P2r3nPsJnr0BpBjbsfTz19ItAY0K57fxxmkGGajYhnO6-5AaVddjslWQrV_8c1ZDkgnbw1ZEKH0T89MGfQ2NRmmxZ20BD2AbNHuE2qeJqTBdy6jzwAL_Tt3wTWKsNRASeNlviEei7TkvQs'
```

Just in case, a response should look like
```JSON
{"user_uuid":"2790c000-377b-11e7-9680-27dc27e9ebca","domain_uuid":"278ece70-377b-11e7-a380-035c4b522c13","username":"gruzua","contact_uuid":"278fb7b0-377b-11e7-b558-9f39190a83d5","user_status":null,"api_key":null,"user_enabled":"true","add_user":"admin","add_date":"2017-05-13 01:26:14"}
```