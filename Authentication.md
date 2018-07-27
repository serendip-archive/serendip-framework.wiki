# 🔑  Authentication
Authenction in Serendip framework handled by AuthController and AuthService.
___
## AuthService
AuthService includes a set of simplified API's to work around with.

#### Dependencies
* DbService
* EmailService

### Configuration
```javascript
export interface AuthServiceOptionsInterface {
    /**
     * in milliseconds
     */
    tokenExpireIn?: number;
    /**
    * maximum token count per user
    */
    maxTokenCount?: number;
    mobileConfirmationRequired?: boolean;
    emailConfirmationRequired?: boolean;
    smsProvider?: string;
}
```
### usage
```javascript
var serendip = require('..');


serendip.DbService.configure({
    mongoDb: 'serendipTests',
    mongoUrl: 'mongodb://localhost:27017'
})

serendip.AuthService.configure({
    emailConfirmationRequired: false,
    maxTokenCount: 20,
    mobileConfirmationRequired: false,
    smsProvider: null,
    tokenExpireIn: 30000
});

serendip.start({
    services: [serendip.AuthService, serendip.EmailService, serendip.ViewEngineService, serendip.DbService],
    controllers: [serendip.AuthController],
    cpuCores: 1,
    httpPort: 3000,
    cors: '*'
})
    .then(() => console.log('server started!'))
    .catch((e) => console.error(e));
```
### Oauth2
Serendip implements some of OAuth2.0 Grant Types. The OAuth 2.0 framework specifies several grant types for different use cases, as well as a framework for creating new grant types.
...
#### Register account 
curl:
```curl 
curl -X POST \
  http://localhost:3000/api/auth/register \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  -d 'username=mickey_mouse&password=Hard_Pa2ssWord&mobile=09129876543'
```
jquery AJAX:
```javascript
var settings = {
  "async": true,
  "crossDomain": true,
  "url": "http://localhost:3000/api/auth/register",
  "method": "POST",
  "headers": {
    "Content-Type": "application/x-www-form-urlencoded",
  },
  "data": {
     // required
    "username": "mickey_mouse",
     // required
    "password": "Hard_Pa2ssWord",
    // optional | required if mobileConfirmationRequired is set to true
    "mobile": "09129876543",
    // optional | required if emailConfirmationRequired is set to true
    "email": "email@example.com",
  }
}

$.ajax(settings).done(function (response) {
  console.log(response);
});
```
#### Password Grant Type
example:
```curl
curl -X POST \
  http://localhost:3000/api/auth/token \
  -d 'username=U_S_E_R&password=P_A_A_S&grant_type=password'
```
result will implement this interface
```javascript

export interface AccessTokenResponseInterface {
    token_type: string;
    // Expires in seconds
    expires_in: number;
    // Expires at date number
    expires_at: number;
    refresh_token: string;
    access_token: string;
}
```
* Refresh Token
example:
```curl
curl -X POST \
  http://localhost:3000/api/auth/token \
  -d 'refresh_token=T_O_K_E_N&grant_type=refresh_token'
```
result will implement AccessTokenResponseInterface
* Authorization Code
> it's planned.
* Client Credentials
> it's planned.



