# API Reference

The API accepts only JSON requests. Please make sure you're setting Content-Type: application/jsonin your request header. 

Get requests are nos supported, API will return an error message containing the following message:

```json
{
    "status":"Failed",
    "message":"This method does not support GET requests.",
}
```

Any not registered endpoint returns 404 containing the message "You've just found a wall."

## Request responses

All responses has the same schema:

* **status**: Contains response status, it could be *Failed* or *Success*.
* **message**: Tells why the call failed or contains a Success message.
* **data**: Response data containing requested info such as registered users e-mails.
* **_hidden_data**: Super Admin users also receives extra info sucha as database ID's or auth tokens.

## Authentication

Most og the API calls require an auth dict contaning one of the following options:

* User's e-mail/password
* User's API token (not implemented yet)
* Session Token (not implemented yet)

All endpoints which require *auth* will return a failes response if auth process fails:
```json
{
    "status":"Failed",
    "message":"Wrong e-mail or password."
}
```

Let's review the API endpoints.

## Endpoints

#### /login

Users are able to login into **Daedalus-Core** using this endpoint:

**/login** only requires the auth data:

Example request
```bash
curl --header "Content-Type: application/json" --request POST --data '{"auth": {"email":"admin@daedalus-project.io","password":"this_is_a_failed_password"}}' https://api.daedalus-project.io/login
```

**Responses**

Failed response:
```json
{
    "status":"Failed",
    "message":"Wrong e-mail or password."
}
```

Success response:
```json
{
    "status":"Success",
    "message":"Auth Successful.",
    "data":{
        "user":{
            "name":"NoAdmin",
            "surname":"User",
            "email":"notanadmin@daedalus-project.io",
            "phone":"",
            "is_admin":0,
            "api_key":"lTluauLErCtXhbBdyxfpVHpdodiBaJb"
        }
    }
}
```

Superadmin success response:
```json
{
    "status":"Success",
    "message":"Auth Successful.",
    "data":{
        "user":{
            "name":"Admin",
            "surname":"User",
            "email":"admin@daedalus-project.io",
            "phone":"",
            "is_admin":1,
            "api_key":"lTluauLErCtXhbBdyxfpVHpdodiBaJb"
        }
    }
    "_hidden_data":{
        "user":{
            "id":1
        }
    }
}
```

#### /imadmin

Returns if authenticated user is an admin.

**/imadmin** only requires the auth data:

Example request
```bash
curl --header "Content-Type: application/json" --request POST --data '{"auth": {"email":"admin@daedalus-project.io","password":"this_is_a_correct_password"}}' https://api.daedalus-project.io/imadmin
```
**Responses**

Failed response:
```json
{
    "status":"Failed",
    "message":"You are not an admin user."
    "data":{
        "imadmin":0
    }
}
```

Sucess response:
```json
{
    "status":"Success",
    "message":"You are an admin user."
    "data":{
        "imadmin":1
    }
}
```

Super Admin sucess response:
```json
{
    "status":"Success",
    "message":"You are an admin user."
    "data":{
        "imadmin":1
    }
    "_hidden_data":{
        "user":{
            "id":1
        }
    }    
}
```