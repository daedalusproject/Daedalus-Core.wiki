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

* [/login](https://github.com/daedalusproject/Daedalus-Core/wiki/API#login)
* [/imadmin](https://github.com/daedalusproject/Daedalus-Core/wiki/API#imadmin)
* [/createorganization](https://github.com/daedalusproject/Daedalus-Core/wiki/API#createorganization)
* [/registernewuser](https://github.com/daedalusproject/Daedalus-Core/wiki/API#registernewuser)
* [/showmyregisteredusers](https://github.com/daedalusproject/Daedalus-Core/wiki/API#showmyregisteredusers)
* [/confirmregistration](https://github.com/daedalusproject/Daedalus-Core/wiki/API#confirmregistration)

#### /login

Users are able to login into **Daedalus-Core** using this endpoint:

**/login** only requires the auth data:
```json
{
    "auth": {
        "email":"admin@daedalus-project.io",
        "password":"this_is_a_correct_password",
    },
}
```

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
```json
{
    "auth": {
        "email":"admin@daedalus-project.io",
        "password":"this_is_a_correct_password",
    },
}
```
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

#### /createorganization 

Admin users are able to create corganizations

**/createorganization** requires the auth data and organization_data.

*organization_data* only contains a the organization name so far.
```json
{
    "auth": {
        "email":"admin@daedalus-project.io",
        "password":"this_is_a_correct_password",
    },
    "organization_data": {
        "name":"My Organization",
    }
}
```

Example request
```bash
curl --header "Content-Type: application/json" --request POST --data '{"auth": {"email":"admin@daedalus-project.io","password":"this_is_a_correct_password"},{"organization_data": {"name":"My Organization"}}' https://api.daedalus-project.io/createorganization
```

**Responses**

Failed (Non admin user creting an organization):
```json
{
    "status":"Failed",
    "message":"You are not an admin user."
    "data":{
        "imadmin":0
    }
}
```

Failed (organization data not attached):
```json
{
    "status":"Failed",
    "message":"Invalid organization data.",
}
```

Success response:
```json
{
    "status":"Success",
    "message":"Organization created.",
}
```

Super Admin success response:
```json
{
    "status":"Success",
    "message":"Organization created.",
    "_hidden_data":{
        "organization_id":6,
        "organization_group_role_id":6,
        "user_organization_id":5,
        "organization_group_id":6
    },
}
```

#### /registernewuser

Admin users are able to register new users, new users can be registered as admin users.

**/registernewuser** requires the auth data and new user data.

```json
{
    "auth": {
        "email":"admin@daedalus-project.io",
        "password":"this_is_a_correct_password",
    },
    "new_user_data": {
        "name":"New",
        "surname":"User",
        "email":"newuser@example.com",
    }
}
```

If one of the data fields is not sent with the request data API will send a failed message.

**Responses**

Failed (Non admin user creting an organization):
```json
{
    "status":"Failed",
    "message":"You are not an admin user."
    "data":{
        "imadmin":0
    }
}
```

Failed (user data not attached):
```json
{
    "status":"Failed",
    "message":"Invalid user data.",
}
```

Failed (user e-mail not attached):
```json
{
    "status":"Failed",
    "message":"No email supplied.",
}
```

Failed (invalid user e-mail):
```json
{
    "status":"Failed",
    "message":"Provided e-mail is invalid.",
}
```

Failed (user is already registered):
```json
{
    "status":"Failed",
    "message":"There already exists a user using this e-mail.",
}
```

Success response:
```json
{
    "status":"Success",
    "message":"User has been registered.",
}
```

Super Admin success response:
```json
{
    "status":"Success",
    "message":"Organization created.",
    "_hidden_data":{"user":{
        "auth_token":"to7im.kS.66mbjIIL4UO.7l1fQlEN9moq8NhLm93DgMNd3OFouUxLVmtxATf/0jq","
        email":"otheruser@daedalus-project.io"
        },
    },
}
```

#### /showmyregisteredusers

Admin users are able to show its registerd new users, new users can be registered as admin users.

After register a new user, an e-mauil is sent to that user.

**/showmyregisteredusers** requires only the auth data.

**Responses**

Failed (Not an admin user):
```json
{
    "status":"Failed",
    "message":"You are not an admin user."
    "data":{
        "imadmin":0
    }
}
```

Success response:
```json
{
    "status":"Success",
    "registered_users":{
        "otheradmin@daedalus-project.io":{
            "data":{
                "user":
                {
                    "active":0,
                    "surname":"Admin",
                    "email":"otheradmin@daedalus-project.io",
                    "name":"Other","
                    is_admin":1
                }
            }
        }
    }
}
```

Super Admin success response:
```json
{
    "status":"Success",
    "registered_users":{
        "othernotanadmin@daedalus-project.io":{
            "data":{
                "user":{
                    "surname":"Not Admin",
                    "is_admin":0,
                    "active":0,
                    "name":"Other",
                    "email":"othernotanadmin@daedalus-project.io"
                }
            },
            "_hidden_data":{
                "user":{
                    "id":6,
                    "auth_token":"ujzv0REVDN/EHfAPWxwxzGenDFqTh3Pgnv3KWKhRvDLKgoWuPbLIItUrvwVrdNvY"
                }
            }
        },
        "anotheradmin@daedalus-project.io":{
            "data":{
                "user":{
                    "email":"anotheradmin@daedalus-project.io",
                    "is_admin":1,
                    "active":0,
                    "name":"Another",
                    "surname":"Admin"
                }
            },
            "_hidden_data":{
                "user":{
                    "id":8,
                    "auth_token":"ftji/HR7ACgSNzqWYs/LHvWwFkM3SFpl673sjMieDh6MouypYgCKz6a8sbqDoI20"
                }
            }
        }
    }
}
```

#### /confirmregistration

New users confirm its registration using this endpoint.

Request auth has to contain an auth token (sended by email) and it's new password. Password has to be logner than 12 characters and must contain upper and lowerr letters and simbols to be accepted.

After confirm registration, auth user is changed.

Example request:
```json
{
    "auth": {
        "auth_token":"gqYyhZWMffFm9WK6q/2376cqSoRxOS9EdUBrQnPpUnVB0/Fb/3t1cQXPfIr.X5_",
        "password":"this_is_a_correct_password",
    },
}
```

**Responses**

Failed (invalid auth token):
```json
{
    "status":"Failed",
    "message":"Invalid Auth Token.",
}
```

Failed (auth token is valid but password is not provided):
```json
{
    "status":"Failed",
    "message":"Valid Auth Token found, enter your new password.",
}
```

Failed (auth token is valid but password is not strong enough):
```json
{
    "status":"Failed",
    "message":"Password is invalid.",
}
```

Success response:
```json
{
    "status":"Success",
    "message":"Account activated.",
}
```
