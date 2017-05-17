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
      - [Response example](#response-example-2)
      - [Authenticated request example](#authenticated-request-example-1)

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

```
HTTP/1.1 200 OK
Server: nginx/1.10.3
Content-Type: application/json
Transfer-Encoding: chunked
Connection: keep-alive
Cache-Control: no-cache, private
Date: Wed, 17 May 2017 17:08:09 GMT
Set-Cookie: refreshToken=eyJpdiI6InkyR1pWc0VNcGdxcnBObTBkUE1Qd0E9PSIsInZhbHVlIjoib1RpRjNLUXBSWitnSDNoaGg1bHdnWmhJOWRMTmp6WFkxc0pCRk5PVDhVcVpcL0MrQk41U0phM0E3THdCVHB3OVpGNUVaTnFsMDNBWjdFZVhGUHhJQ29LOFRMQ0NtVEFkaGQyMkJ5T2pTck91eVNldWVaTWVsU1AzQ1N5ejBFeCtMcHpITkV4dkJaMEp0cXM2bjRFUVwvZTZQdmRLREpUYndDbVZDbXNzUUowWEg5elZOc2dDZW85RHhLbGxUaHpwRjk3U3IwU1BTT3BCTDZSbXBPbE1LaU1GRmNnSTZWSFlHdlV5ZmFCOVk4YmhTR3A5ZnY5c2VmSWJBcFlyY3dCNXo3dWI2MVdcL3lsMXE3eEFuOGRmUE9XZ2RIT0ZKTTZXbU90VHBZKzcyZEpYOHZBQWgyYTJBQkFCNkNIWkVGRmhSUk5lSTFNcHBwUkNOQ0d5ODg2cWN4S2pSXC9sRm9JVVV3UVBuTFFoWXpHamdDTXMzd0tPTjBFWTVqNGJjK3hwRjdreU9BRUVtT0JDM1wvVmZ4QVRQa2VKeEVHeCtVNVRETGtNcVVBeVZDQytBZ1ZZQTZpV1FDREVrV3p1ZUJ1V2dyb0Fmb21nVzhuRmRVWVl2U0swY2xScmNkT2ZwQjMrWUZoTk5CTVROT3ZzdHVlRFJSSlhtZk41OFVnd080R3BCN3dUYXYxWXduY3ZSQWFFbDNtYU5GOUxvdjEramdrRWtZM0ZFM1wvcjhpcVMrdmNZNTFsRm5BbHljOHpLT0hIK0hCSEI2ZGZldDFOd1duMnU2ZVwvdjFQemZhckZUTlJKaCtWajg2K1RYaXh1dWVYZmNWWm85VHE1Q2wzWDVTM0Q5OFwvQjVNSTdoWHlvM3JCWmpYRVR5bU4wUmZzVUdPNExSWmtWXC9NQk96NDluZVNHQzNpRTlcL1hMY1JDRXRZQlA1SGxURDV5Smx0UlZcL1RXc0djWW5ESmE2R2REQUlONEcyZ1VYWWw4QlpRUVJJTENKNWlnbW52eE42SlRaRUZrTm1JUDZpbGVOZHR3SVdJckdZWTlFTWhucTV2Rk1WZ1lsV2RvN1BQWXNFTGMzN2JYOWYzMjVrYStDR1VtQ3RWNTcxK0lST1RGTXZvUzhpS21haHZKUkNWYVBvTUgzWkVcL0U5STRzUVV6NldRTGJvN0hSdlYxZkZuXC9QU3BoUENKVm1kTkhKTW5RaEJQcEZTNlMybFp6NU1SaklpTzZlRzhEUVRUS2FHS0ZOcjVwZVNVem95UT0iLCJtYWMiOiIwZmMwZmQwZWFjZmY3Y2JlMjc2ZjMzNWIxMTJkODcxOTAwYzg5OWU2NWFkMGY0MDM3OTFhNDQxNzg4NmYzY2ZmIn0%3D; expires=Mon, 07-Jan-2019 17:08:09 GMT; Max-Age=51840000; path=/; HttpOnly


```

*JSON part example*

```JSON
{
    "access_token":"eyJ0eXAiOiJKV1QiLCJhbGciOiJSUzI1NiIsImp0aSI6ImQwYTllZjU2Y2VkYWEzYmE5NzdiMWU2MDk0MzU0YjdiN2QwNTExNjUyNWU3ZDEyMTcyYjEyZTIyZTQyMDMzZDYxMTEwMzg4MThmYzg0MmI3In0.eyJhdWQiOiIyIiwianRpIjoiZDBhOWVmNTZjZWRhYTNiYTk3N2IxZTYwOTQzNTRiN2I3ZDA1MTE2NTI1ZTdkMTIxNzJiMTJlMjJlNDIwMzNkNjExMTAzODgxOGZjODQyYjciLCJpYXQiOjE0OTUwNDA4ODksIm5iZiI6MTQ5NTA0MDg4OSwiZXhwIjoxNDk1MDQxNDg5LCJzdWIiOiIyNzkwYzAwMC0zNzdiLTExZTctOTY4MC0yN2RjMjdlOWViY2EiLCJzY29wZXMiOltdfQ.BydfrENxU85RjpF0-rEyolFDIfN9-i37dmgrKG25XHYF8YvBWlSBj_a_BLfW5gA6tRWNeNVVxULJ93X5N2aaV4CG1R7HEAiCYDYioHaSKIU-6lAP-BlXBM4O4Xh51qjihZcV2Zc_B7f6KtwRN0Ex_vUvaP76THZWMLg-UYd0_x8MblWMpOEVTr6uIMIq1kfFkDc81SO7TaU_8C-VPPu0HGemeEYhjJ_gNeyBWGujPebOe1O01TwTPVNWm4iXW7o9ovzCoCNGKtyi8a-o9ir4YT86e5ydXPjTl0ASENv-IP7DiABFGcV7ikcuq5SqpWCfoDd3ltSbu1mkRBPM4m8y_mG-cv4TUCk1rNGe6lDU0NwZCzuDfTxNNVXC-uUf5x9xI9dGshKeRnP3J5Im_mg6MiDqP5TQY-EApOtL0sFdWwb8sVoGFpGgowom3WKtWblbeHbjwy_i2xiIrrTQWZMVP4k2rcLysvQts_AUj7HjJwe_ZFRl8wDYvyNMmPZkVw5QFfPzh0x8rjI_CswI0mRUi-QUdLPkajoPvpIpTCxbAMaNuPeD-2FHFLqq67WQg7QGtXduFJk6pRIiHRJ8S8-6QrB3U1Ftps7_TbTO2WHZa9u0cvxiSvdV4SWmO41bQZr-szIZiVCQ3_6A8k4mCEiVULcqRwfFvYPLLGeBiHL2O30",
    "expires_in":600,
    "user_uuid":"2790c000-377b-11e7-9680-27dc27e9ebca"
}
```

#### Authenticated request example

Let's request logged in user's information using the access token.

In the example we get current user information (the logged in user is determined by the *Access token*) based on an access token.

```bash
curl -kX GET https://enli01.tk:444/user  -H 'Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJSUzI1NiIsImp0aSI6ImM5Yzk1YzEzZWVkZWNiMDUxY2QxYTBiYzk3YzE5NTc5MTU0MmY1NDUyMTI4YWM1MGMyY2NkYWU5MTRiZDNiODU2Nzg1Y2UwYjZiOTRlMzYxIn0.eyJhdWQiOiIyIiwianRpIjoiYzljOTVjMTNlZWRlY2IwNTFjZDFhMGJjOTdjMTk1NzkxNTQyZjU0NTIxMjhhYzUwYzJjY2RhZTkxNGJkM2I4NTY3ODVjZTBiNmI5NGUzNjEiLCJpYXQiOjE0OTUwMzQ3MDAsIm5iZiI6MTQ5NTAzNDcwMCwiZXhwIjoxNDk1MDM1MzAwLCJzdWIiOiI0NGY1YmQ1MC0zNzc4LTExZTctOGZlYy03NWVlMDUxMGVmZjQiLCJzY29wZXMiOltdfQ.KqepPr7ZLqJJ751gknBM13vScDwmfqdQKUa_IM_JUcKtCSWZCRMDeLwGMN0CIbnaNHx0RRzSxv6uanERQ4R8QiFOx51xTe9ZDP_AAb9yh0WXMBbU510uHe7jsSvFMM5lBiA4IM1fNTn4tSdzH6sa3lV-tCPT7V5Qi5cYrlzNgaZJZ7GySGKJspk4wB4HXh4eUfiasLL_c1A3SB6zWw4KrNSAafrBhh5TXb_Hbr-Gqm93wmzxyegqhgYkEvRMHnOxljE43yJzCy9UiUkidj_mfjtBHHLTB0qrgLWRybPC4cCNHNaHsiA6-QOLzjti0G2bMfPBdFc-iafPa_DFFgdGR5NsT3LM2Pvmu0nbJ3f-bw0uExkTqiiCL6DeHOBxDeC7h5YZa2O72oTafFFz5Gw14D6mQLrt3LBllUIILC6dxNv9YXlcKtWCPkRuYPOCYhFFxU3FvxMar9iXRjNkJWoAuMubFBBU3tN-uRQqyhjCj-PTErq1UdsMNkgpnZPl5v33oGKki5hFESeO8m4fh_7e8akDzwtw3P2r3nPsJnr0BpBjbsfTz19ItAY0K57fxxmkGGajYhnO6-5AaVddjslWQrV_8c1ZDkgnbw1ZEKH0T89MGfQ2NRmmxZ20BD2AbNHuE2qeJqTBdy6jzwAL_Tt3wTWKsNRASeNlviEei7TkvQs'
```

Just in case, a response should look like
```JSON
{

    "user_uuid":"2790c000-377b-11e7-9680-27dc27e9ebca",
    "domain_uuid":"278ece70-377b-11e7-a380-035c4b522c13",
    "username":"gruzua",
    "contact_uuid":"278fb7b0-377b-11e7-b558-9f39190a83d5",
    "user_status":null,
    "api_key":null,
    "user_enabled":"true",
    "add_user":"admin",
    "add_date":"2017-05-13 01:26:14"

}
```# Create an extension (SIP phone number)

This will register an extension to the logged in user inside the user domain context. Which user is logged in and into which domain is determined by the *Access token* (See [# Login and authentication](#login-and-authentication) how to get the access token).

The following example will create an extension (SIP phone number) **100** with password **100**

```
curl -kX POST https://enli01.tk:444/extension  -H 'Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJSUzI1NiIsImp0aSI6IjIzZTZhZGExM2FhYzM2YTVkNmQxZWM1MDY5YTM3MGYxOGU3MzdjMDhmOGFmN2FiMzI5MGI0N2I2NGI1YzU4Mjg2MTMxNWUyMTNiNzcwMTBmIn0.eyJhdWQiOiIyIiwianRpIjoiMjNlNmFkYTEzYWFjMzZhNWQ2ZDFlYzUwNjlhMzcwZjE4ZTczN2MwOGY4YWY3YWIzMjkwYjQ3YjY0YjVjNTgyODYxMzE1ZTIxM2I3NzAxMGYiLCJpYXQiOjE0OTQ2Mzk3MTcsIm5iZiI6MTQ5NDYzOTcxNywiZXhwIjoxNDk0NjQwMzE3LCJzdWIiOiI1MjEzMTEwMC0zNzdkLTExZTctYTdmZS1mN2JjZTJlNDIyM2EiLCJzY29wZXMiOltdfQ.qiA48iJtZzLtIzLVMzp57Ac8g-ZJd0uGpL4fiShVSbVwRnVn2c6oVqdIR599gRuuMLjqRi6RIDcOSh_8lBwCP-8uSOmjsU-IHaPdUnXdfXKmA8CMWdWroPBVsgY4kF0sCRpY6X_lvrJ1YOufaPTzmKiEli6fgYTGxxLuUWG4X4ReG3bJc5CbCIAUQnp38pke_IHcLwJ1RFVIKSUIdM3bwBR1iNd1TcnfVTW7p1TCXKy44xAuARL_htHGIwYbBQcS3mHMGGKdIW3l0Ou2pXjMbJUFRVIYioOteMerP-51GWDhzuQkZjKMneDd4mDqg8-ZnvGkmMC6CJ_HHcfO97Ct9R2E1Y3smEdnaOP9FHklj4nY33Si2BJVYWYASBgS2igIQdQ9GitE4FxFtVRSsrpQ4YFTtx4xtiAxBpJOv-9t-ixRFZBC22jyJVuU93MNf1iLIkWG5vtKeW7o7gAsnpHxTVqLCEYvfVan5aHg_ks-nGU-N5GgCOUR4bD6LGOpVEseOJL6f7r53ONP9-Fa4O9n0E2ZCq3oqhm9Vkl6pRegimsPa7O5HIadVYeiXZlqhyKVeMDGY10A4hr5njh8QyI3J-mBZdaUU55jVUh04ojcrTrSYu-Kj7-M2g0EsQRhNtigfRx3OegUmmvUXSG1iQ-XnOpovEUOYFU53kxfCTeThqc\
Content-Type:application/json' -d '
{
"extension":{
    "extension":"100",
    "password":"100"
}
}'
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

```
HTTP/1.1 200 OK
Server: nginx/1.10.3
Content-Type: application/json
Transfer-Encoding: chunked
Connection: keep-alive
Cache-Control: no-cache, private
Date: Wed, 17 May 2017 17:08:09 GMT
Set-Cookie: refreshToken=eyJpdiI6InkyR1pWc0VNcGdxcnBObTBkUE1Qd0E9PSIsInZhbHVlIjoib1RpRjNLUXBSWitnSDNoaGg1bHdnWmhJOWRMTmp6WFkxc0pCRk5PVDhVcVpcL0MrQk41U0phM0E3THdCVHB3OVpGNUVaTnFsMDNBWjdFZVhGUHhJQ29LOFRMQ0NtVEFkaGQyMkJ5T2pTck91eVNldWVaTWVsU1AzQ1N5ejBFeCtMcHpITkV4dkJaMEp0cXM2bjRFUVwvZTZQdmRLREpUYndDbVZDbXNzUUowWEg5elZOc2dDZW85RHhLbGxUaHpwRjk3U3IwU1BTT3BCTDZSbXBPbE1LaU1GRmNnSTZWSFlHdlV5ZmFCOVk4YmhTR3A5ZnY5c2VmSWJBcFlyY3dCNXo3dWI2MVdcL3lsMXE3eEFuOGRmUE9XZ2RIT0ZKTTZXbU90VHBZKzcyZEpYOHZBQWgyYTJBQkFCNkNIWkVGRmhSUk5lSTFNcHBwUkNOQ0d5ODg2cWN4S2pSXC9sRm9JVVV3UVBuTFFoWXpHamdDTXMzd0tPTjBFWTVqNGJjK3hwRjdreU9BRUVtT0JDM1wvVmZ4QVRQa2VKeEVHeCtVNVRETGtNcVVBeVZDQytBZ1ZZQTZpV1FDREVrV3p1ZUJ1V2dyb0Fmb21nVzhuRmRVWVl2U0swY2xScmNkT2ZwQjMrWUZoTk5CTVROT3ZzdHVlRFJSSlhtZk41OFVnd080R3BCN3dUYXYxWXduY3ZSQWFFbDNtYU5GOUxvdjEramdrRWtZM0ZFM1wvcjhpcVMrdmNZNTFsRm5BbHljOHpLT0hIK0hCSEI2ZGZldDFOd1duMnU2ZVwvdjFQemZhckZUTlJKaCtWajg2K1RYaXh1dWVYZmNWWm85VHE1Q2wzWDVTM0Q5OFwvQjVNSTdoWHlvM3JCWmpYRVR5bU4wUmZzVUdPNExSWmtWXC9NQk96NDluZVNHQzNpRTlcL1hMY1JDRXRZQlA1SGxURDV5Smx0UlZcL1RXc0djWW5ESmE2R2REQUlONEcyZ1VYWWw4QlpRUVJJTENKNWlnbW52eE42SlRaRUZrTm1JUDZpbGVOZHR3SVdJckdZWTlFTWhucTV2Rk1WZ1lsV2RvN1BQWXNFTGMzN2JYOWYzMjVrYStDR1VtQ3RWNTcxK0lST1RGTXZvUzhpS21haHZKUkNWYVBvTUgzWkVcL0U5STRzUVV6NldRTGJvN0hSdlYxZkZuXC9QU3BoUENKVm1kTkhKTW5RaEJQcEZTNlMybFp6NU1SaklpTzZlRzhEUVRUS2FHS0ZOcjVwZVNVem95UT0iLCJtYWMiOiIwZmMwZmQwZWFjZmY3Y2JlMjc2ZjMzNWIxMTJkODcxOTAwYzg5OWU2NWFkMGY0MDM3OTFhNDQxNzg4NmYzY2ZmIn0%3D; expires=Mon, 07-Jan-2019 17:08:09 GMT; Max-Age=51840000; path=/; HttpOnly


```

*JSON part example*

```JSON
{
    "access_token":"eyJ0eXAiOiJKV1QiLCJhbGciOiJSUzI1NiIsImp0aSI6ImQwYTllZjU2Y2VkYWEzYmE5NzdiMWU2MDk0MzU0YjdiN2QwNTExNjUyNWU3ZDEyMTcyYjEyZTIyZTQyMDMzZDYxMTEwMzg4MThmYzg0MmI3In0.eyJhdWQiOiIyIiwianRpIjoiZDBhOWVmNTZjZWRhYTNiYTk3N2IxZTYwOTQzNTRiN2I3ZDA1MTE2NTI1ZTdkMTIxNzJiMTJlMjJlNDIwMzNkNjExMTAzODgxOGZjODQyYjciLCJpYXQiOjE0OTUwNDA4ODksIm5iZiI6MTQ5NTA0MDg4OSwiZXhwIjoxNDk1MDQxNDg5LCJzdWIiOiIyNzkwYzAwMC0zNzdiLTExZTctOTY4MC0yN2RjMjdlOWViY2EiLCJzY29wZXMiOltdfQ.BydfrENxU85RjpF0-rEyolFDIfN9-i37dmgrKG25XHYF8YvBWlSBj_a_BLfW5gA6tRWNeNVVxULJ93X5N2aaV4CG1R7HEAiCYDYioHaSKIU-6lAP-BlXBM4O4Xh51qjihZcV2Zc_B7f6KtwRN0Ex_vUvaP76THZWMLg-UYd0_x8MblWMpOEVTr6uIMIq1kfFkDc81SO7TaU_8C-VPPu0HGemeEYhjJ_gNeyBWGujPebOe1O01TwTPVNWm4iXW7o9ovzCoCNGKtyi8a-o9ir4YT86e5ydXPjTl0ASENv-IP7DiABFGcV7ikcuq5SqpWCfoDd3ltSbu1mkRBPM4m8y_mG-cv4TUCk1rNGe6lDU0NwZCzuDfTxNNVXC-uUf5x9xI9dGshKeRnP3J5Im_mg6MiDqP5TQY-EApOtL0sFdWwb8sVoGFpGgowom3WKtWblbeHbjwy_i2xiIrrTQWZMVP4k2rcLysvQts_AUj7HjJwe_ZFRl8wDYvyNMmPZkVw5QFfPzh0x8rjI_CswI0mRUi-QUdLPkajoPvpIpTCxbAMaNuPeD-2FHFLqq67WQg7QGtXduFJk6pRIiHRJ8S8-6QrB3U1Ftps7_TbTO2WHZa9u0cvxiSvdV4SWmO41bQZr-szIZiVCQ3_6A8k4mCEiVULcqRwfFvYPLLGeBiHL2O30",
    "expires_in":600,
    "user_uuid":"2790c000-377b-11e7-9680-27dc27e9ebca"
}
```

#### Authenticated request example

Let's request logged in user's information using the access token.

In the example we get current user information (the logged in user is determined by the *Access token*) based on an access token.

```bash
curl -kX GET https://enli01.tk:444/user  -H 'Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJSUzI1NiIsImp0aSI6ImM5Yzk1YzEzZWVkZWNiMDUxY2QxYTBiYzk3YzE5NTc5MTU0MmY1NDUyMTI4YWM1MGMyY2NkYWU5MTRiZDNiODU2Nzg1Y2UwYjZiOTRlMzYxIn0.eyJhdWQiOiIyIiwianRpIjoiYzljOTVjMTNlZWRlY2IwNTFjZDFhMGJjOTdjMTk1NzkxNTQyZjU0NTIxMjhhYzUwYzJjY2RhZTkxNGJkM2I4NTY3ODVjZTBiNmI5NGUzNjEiLCJpYXQiOjE0OTUwMzQ3MDAsIm5iZiI6MTQ5NTAzNDcwMCwiZXhwIjoxNDk1MDM1MzAwLCJzdWIiOiI0NGY1YmQ1MC0zNzc4LTExZTctOGZlYy03NWVlMDUxMGVmZjQiLCJzY29wZXMiOltdfQ.KqepPr7ZLqJJ751gknBM13vScDwmfqdQKUa_IM_JUcKtCSWZCRMDeLwGMN0CIbnaNHx0RRzSxv6uanERQ4R8QiFOx51xTe9ZDP_AAb9yh0WXMBbU510uHe7jsSvFMM5lBiA4IM1fNTn4tSdzH6sa3lV-tCPT7V5Qi5cYrlzNgaZJZ7GySGKJspk4wB4HXh4eUfiasLL_c1A3SB6zWw4KrNSAafrBhh5TXb_Hbr-Gqm93wmzxyegqhgYkEvRMHnOxljE43yJzCy9UiUkidj_mfjtBHHLTB0qrgLWRybPC4cCNHNaHsiA6-QOLzjti0G2bMfPBdFc-iafPa_DFFgdGR5NsT3LM2Pvmu0nbJ3f-bw0uExkTqiiCL6DeHOBxDeC7h5YZa2O72oTafFFz5Gw14D6mQLrt3LBllUIILC6dxNv9YXlcKtWCPkRuYPOCYhFFxU3FvxMar9iXRjNkJWoAuMubFBBU3tN-uRQqyhjCj-PTErq1UdsMNkgpnZPl5v33oGKki5hFESeO8m4fh_7e8akDzwtw3P2r3nPsJnr0BpBjbsfTz19ItAY0K57fxxmkGGajYhnO6-5AaVddjslWQrV_8c1ZDkgnbw1ZEKH0T89MGfQ2NRmmxZ20BD2AbNHuE2qeJqTBdy6jzwAL_Tt3wTWKsNRASeNlviEei7TkvQs'
```

Just in case, a response should look like
```JSON
{

    "user_uuid":"2790c000-377b-11e7-9680-27dc27e9ebca",
    "domain_uuid":"278ece70-377b-11e7-a380-035c4b522c13",
    "username":"gruzua",
    "contact_uuid":"278fb7b0-377b-11e7-b558-9f39190a83d5",
    "user_status":null,
    "api_key":null,
    "user_enabled":"true",
    "add_user":"admin",
    "add_date":"2017-05-13 01:26:14"

}
```


