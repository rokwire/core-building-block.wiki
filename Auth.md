The Core Building Block (Core BB) includes an auth sub-service that provides the mechanisms used to authenticate and authorize users throughout the Rokwire ecosystem. 

## Authentication
The Core BB supports several authentication types.

### Email
Email authentication can be performed using an email address and password.

#### Email Auth Configuration
In order to allow the system to send emails for [Email Verification](#email-verification) and [Password Reset](#password-reset), the following environment variables must be configured on the Core BB:

* **ROKWIRE_CORE_SMTP_HOST:** The host URL of the SMTP server
* **ROKWIRE_CORE_SMTP_PORT:** The port emails should be sent to on the SMTP server
* **ROKWIRE_CORE_SMTP_USER:** The user name to be used when connecting to the SMTP server
* **ROKWIRE_CORE_SMTP_PASSWORD:** The password to be used when connecting to the SMTP server
* **ROKWIRE_CORE_SMTP_EMAIL_FROM:** The email address to be displayed to the user as the "from" address in the verification emails.

#### Email Sign In
To sign into an existing account, a request must be sent to the [/services/auth/login](https://api.rokwire.illinois.edu/core/doc/ui/index.html#/Services/post_services_auth_login) endpoint with the following `creds` and `params` data in the body.

**creds:**
* **email (string)** - The users email address associated with the account
* **password (string)** - The password associated with the provided email

**params:** 
* **sign_up (boolean)** - A flag indicating whether this request is intended as a sign-up (`true`) or sign-in (`false`) operation. If the `sign_up` param is not specified, the Core BB will check if the credentials match an existing account and automatically attempt to sign in if one is found, or sign up if not.

Below is an example of these elements for a sign-in request:
```json
{
	"auth_type": "email",
	...
	"creds": {
		"email": "test@example.com", 
		"password": "test12345"
	},
	"params":{
		"sign_up": false
	},
	...
}
```

If the credentials are verified successfully, the account data and tokens will be returned.

#### Email Sign Up
To sign up for a new account using the email auth type, a request must be sent to the [/services/auth/login](https://api.rokwire.illinois.edu/core/doc/ui/index.html#/Services/post_services_auth_login) endpoint with the following `creds` and `params` data in the body.

**creds:**
* **email (string)** - The users email address to be associated with the new account
* **password (string)** - The password to be associated with the provided email

**params:** 
* **sign_up (boolean)** - A flag indicating whether this request is intended as a sign-up (`true`) or sign-in (`false`) operation. If the `sign_up` param is not specified, the Core BB will check if the credentials match an existing account and automatically attempt to sign in if one is found, or sign up if not. 
* **confirm_password** - The contents of the password confirmation field to ensure that the user did not mistype their password. This field must match the `password` fields in the `creds` object. Ideally, this match should be confirmed locally on the client as well to avoid unnecessary requests.

Below is an example of these elements for a sign-up request:
```json
{
	"auth_type": "email",
	...
	"creds": {
		"email": "test@example.com", 
		"password": "test12345"
	},
	"params":{
		"sign_up": true,
		"confirm_password": "test12345"
	},
	...
}
```

Once the sign up request completes successfully, the user must perform [Email Verification](#email-verification).

#### Email Verification
Email verification can (and should) be performed after a user signs up before they are able to access their account. Enabling this will send the user a verification email after [Email Sign Up](#email-sign-up) with a link that they must click before they will be able to login. This link will expire after some time. Once the link expires, a new one will be generated and sent automatically the next time the user attempts to sign in.

To support this feature, the configurations described in [Email Auth Configuration](#email-auth-configuration) must be completed. 

> **Note:** While highly discouraged in a production system, email verification may be disabled by setting the "verify_email" param to `false` on the email auth type. This will allow users to sign up and login with this auth type without verifying their email address.

#### Password Reset
Users may reset their password by sending a request to the [/services/auth/credential/forgot/initiate](https://api.rokwire.illinois.edu/core/doc/ui/index.html#/Services/post_services_auth_credential_forgot_initiate) endpoint. This will send a password reset email to the specified email address with a link that will direct them to a reset password form. 

To support this feature, the configurations described in [Email Auth Configuration](#email-auth-configuration) must be completed. 

### Phone
Phone authentication can be performed through SMS using [Twilio Verify](https://www.twilio.com/verify). Phone authentication can be performed the same way whether or not the user already has an existing account using the [Phone Login](#phone-login) flow.

#### Phone Auth Configuration
In order to enable phone authentication, the following environment variables must be configured on the Core BB:

* **ROKWIRE_CORE_AUTH_TWILIO_ACCOUNT_SID:** The Twilio account SID
* **ROKWIRE_CORE_AUTH_TWILIO_TOKEN:** The Twilio account auth token
* **ROKWIRE_CORE_AUTH_TWILIO_SERVICE_SID:** The Twillio Verify service SID 

#### Phone Login
To initiate a login, a request must be sent to the [/services/auth/login](https://api.rokwire.illinois.edu/core/doc/ui/index.html#/Services/post_services_auth_login) endpoint with the following `creds` data in the body.

**creds:**
* **phone (string)** - The users phone number to be used during authentication

Below is an example of these elements for the intiation request:
```json
{
	"auth_type": "phone",
	...
	"creds": {
		"phone": "+12223334444"
	},
	...
}
```

A verification code will then be sent to the specified phone number via SMS.

To complete the login, a second request must be sent to the [/services/auth/login](https://api.rokwire.illinois.edu/core/doc/ui/index.html#/Services/post_services_auth_login) endpoint with the following `creds` data in the body.

**creds:**
* **phone (string)** - The users phone number to be used during authentication
* **code (string)** - The verification code received via SMS

Below is an example of these elements for a verification request:
```json
{
	"auth_type": "phone",
	...
	"creds": {
		"phone": "+12223334444", 
		"code": "123456"
	},
	...
}
```

If the code is verified successfully, a new account will be created if necessary and the account data and tokens will be returned.

### OpenID Connect (OIDC)
The Core BB provides an OpenID Connect (OIDC) integration to allow organizations to link their existing Single Sign-On (SSO) systems. OIDC authentication can be performed the same way whether or not the user already has an existing account using the [OIDC Login](#oidc-login) flow.

#### OIDC Configuration
In order to enable an OIDC provider, an [Identity Provider]() must be created and configured for each supported [Application Type](). The following configurations are available:

| Name    | Key | Type   | Required | Description | 
|---------| ----|--------|----------|-------------|
| Host    | host | string | true | The host URL for the OIDC provider. |
| Authorization URL | authorize_url | string | false | The full URL for the "authorize" endpoint of the OIDC provider. If this is not provided, it will default to `{host}/idp/profile/oidc/authorize`. | 
| Token URL | token_url | string | false | The full URL for the "token" endpoint of the OIDC provider. If this is not provided, it will default to `{host}/idp/profile/oidc/token`. |
| User Info URL | userinfo_url | string | false | The full URL for the "userinfo" endpoint of the OIDC provider. If this is not provided, it will default to `{host}/idp/profile/oidc/userinfo`. |
| Scopes | scopes | string | false | Any specific scopes that should be requested from the user. |
| Use Refresh | use_refresh | boolean | false | A flag indicating that the refresh flow should be supported for this OIDC provider. If this is not provided, it will default to `false`. |
| Use PKCE | use_pkce | boolean | false | A flag indicating that the [PKCE Flow](https://datatracker.ietf.org/doc/html/rfc7636) should be supported for this OIDC provider. If this is not provided, it will default to `false`. |
| Client ID | client_id | string | true | The client ID to be used when making requests to the OIDC provider. |
| Client Secret | client_secret | string | false | The client secret to be used when making a "token" request to the OIDC provider. |
| Authorize Claims | authorize_claims | string | false | The claims requested from the OIDC provider to be included in the user's token. |

#### OIDC Login
To login using an OIDC provider, a request should first be made to the [/services/auth/login-url](https://api.rokwire.illinois.edu/core/doc/ui/index.html#/Services/post_services_auth_login_url) endpoint to get a pre-formatted login URL for the specified application. An active `redirect_uri` that deeplinks back into the client application must be provided in the body. This endpoint may return some `params` to be stored on the client and sent in subsequent requests along with the login URL.

The client should then direct the user to the login URL to perform login through the configured SSO webpage. Upon successful completion, the user will be directed to the provided redirect URI. 

> **Note:** For mobile clients, the login URL should be opened in an external browser. Opening SSO webpages in an embedded web view internal to the application is bad practice, as using these embedded web views makes it trivial for the client to capture user credentials and other private information that the client should not be able to access. Many app stores now have policies against such practices, so doing so may result in rejection or removal during the app review process.

Upon receiving the callback from the SSO page at the redirect URI, the client should next, make a request to the [/services/auth/login](https://api.rokwire.illinois.edu/core/doc/ui/index.html#/Services/post_services_auth_login) endpoint with the following `creds` and `params` data in the body.

**creds:** The full redirect request received from the SSO page at the redirect URI. For example, the request may look something like `https://redirect.example.com?code=ai324uith8gSEefesEguorgwsf43`

**params:** Any params that were previously saved from the response from the [/services/auth/login-url](https://api.rokwire.illinois.edu/core/doc/ui/index.html#/Services/post_services_auth_login_url) endpoint.

Below is an example of these elements:
```json
{
	"auth_type": "illinois_oidc",
	...
	"creds": "https://redirect.example.com?code=ai324uith8gSEefesEguorgwsf43",
	"params": {
		"redirect_uri": "https://redirect.example.com",
		"pkce_verifier": "w4iuhfq0u43hfq38ghn3gnSFSFiqp3ugnpugnqiprgUGNPINfsdoirpgia"
	},
	...
}
```

The Core BB will then complete the remainder of the OIDC authentication flow. If it is successful, a new account will be created if necessary and the account data and tokens will be returned. 

The tokens received from the OIDC provider will also be provided to the client in the `params` field of the response. Below is an example of this response:

```json
{
	...
	"params": {
		"oidc_token": {
			"id_token": "<OIDC ID TOKEN>",
			"access_token":	"<OIDC ACCESS TOKEN>",
			"refresh_token": "<OIDC REFRESH TOKEN>",
			"token_type": "Bearer"
		}
		...
	},
	...
}
```

### Coming Soon
Support for the following authentication providers is roadmapped to be added to the Core BB.
* Firebase
* SAML

### Linking Authentication Types
Multiple authentication types can be associated with the same account. For example, a user may initially register for their account using an email and password, then later associate a phone number with that same account. After a new authentication type has been associated, logging in with any of the available auth types will grant access to the same account. 

To link a new auth type, the user must login with a previously associated auth type to get an access token for their account. They can then make a request to the [services/auth/account/auth-type/link](https://api.rokwire.illinois.edu/core/doc/ui/index.html#/Services/post_services_auth_account_auth_type_link) endpoint. Just like when signing up, the user may need to verify the new auth type before they will be able to login with it.

> **Note:** In order to make a request to link a new authentication type, an [Authenticated](#custom-claims) token must be used. This means that the user must be prompted to [Sign In](#sign-in-flow) again if the current [Access Token](#token-types) was generated using the [Refresh Flow](#refresh-flow).

### Service Account Authentication
[Service Accounts]() are accounts intended for use by non-human entities, including [Building Blocks]() and [Third-Party Services](). There are two methods of authenticated that are supported for these accounts.

#### Service Static Tokens
Static Tokens are opaque tokens that can be used to authenticate with a Service Account. To use a static token, a request must be sent to the [/bbs/access-token]() endpoint. The provided static token will be verified and a [Service Access Token](#token-types) will be returned if successful.

#### Service Signatures
Request Signatures can also be used to authenticate services. To enable this flow, the public key of a [Service Key Pair]() must be registered with the Service Account. The service can then make a request to the [/bbs/access-token]() endpoint signing the request using the process described in [Request Signatures](#request-signatures).

If the signature on the request matches one of the approved public keys, a [Service Access Token](#token-types) will be returned.

### Request Signatures
[comment]: # (TODO: Move this description to the auth library documentation)
Request Signatures provide a mechanism to authenticate and verify the integrity of a request. The implmentation of these signatures supported by the Core BB is based on the [HTTP Signatures Draft](https://tools.ietf.org/id/draft-cavage-http-signatures-01.html).

>**Note:** The [Auth Library](https://github.com/rokwire/core-auth-library-go) `sigauth` package implements this signature specification and exposes high level interfaces that can be used to quickly and conveniently sign requests. Using and staying up to date with the Auth Library is the easiest way to ensure your signatures will remain compatible with the Core BB.

#### Signature String
* **request-line** - The request method, URL path, and protocol separated by spaces. For example: `POST /core/bbs/access-token HTTP/1.1`.
* **host** - The "Host" request header
* **date** - The "Date" request header
* **digest** - The "Digest" request header. This should be set to the [base64](https://datatracker.ietf.org/doc/html/rfc4648) encoded [SHA-256](https://datatracker.ietf.org/doc/html/rfc4634) digest of the request body. The hashing algorithm used should be specified in this header as well with the `SHA-256=` prefix. For example, `SHA-256=ARyYYhD+nRoqjgYXkSIyHyq87N/bxhIlt50lSW0D9lM=`.
* **content-length** - The "Content-Length" request header

To construct the Signature String, these headers should be formatted as `{header name}: {header value}`, then joined by newlines (`\n`). For example:

```
POST /core/bbs/access-token HTTP/1.1
host: api.rokwire.illinois.edu
date: Fri, 01 Apr 2022 19:45:31 GMT
digest: SHA-256=ARyYYhD+nRoqjgYXkSIyHyq87N/bxhIlt50lSW0D9lM=
content-length: 141
```

#### Signature
This [Signature String](#signature-string) should then be signed using the private key of the [Service Key Pair](). The Signature should be computed on a [SHA-256](https://datatracker.ietf.org/doc/html/rfc4634) digest of the signature string using the [RSA PSS](https://datatracker.ietf.org/doc/html/rfc4056) algorithm. The result should then be [base64](https://datatracker.ietf.org/doc/html/rfc4648) encoded.


#### Signature Authorization Header
The Signature Authorization Header must then be constructed using the computed Signature. The Signature Authorization Header contains the following components:

| Name    | Key | Type   | Required | Description | 
|---------| ----|--------|----------|-------------|
| Key ID | keyId | string | true | The unique ID for the keypair used to sign the request. |
| Algorithm | algorithm | string | true | The algorithm used to sign the request. This should be `rsa-sha256`. |
| Headers | headers | string | false | The header names to include in the signature string separated by spaces (' '). |
| Extensions | extensions | string | false | Any additional information that should be included for protocol extensions. This field is currently unused by the Core BB. |
| Signature | signature | string | true | The [Signature](#signature) described above. |

To construct the Signature Authorization Header, the word "Signature" followed by a space (' '), should be followed by these fields should formatted as `{name}="{value}"`, then joined by commas (`,`). For example:
```
Authorization: Signature keyId="rsa-key-1",algorithm="rsa-sha256",headers="request-line host date digest content-length",signature="Base64(RSA-SHA256(signing string))"
```

## Authorization
The Core BB enables authorization by providing authenticated users with tokens that can be validated by other services in the Rokwire ecosystem. These tokens are [JSON Web Tokens (JWTs)](https://datatracker.ietf.org/doc/html/rfc7519) that encode the relevant information about the user needed to determine what resources they should be able to access.

The public key of the keypair used to sign these tokens is published publicly by the Core BB so that any relying service may easily access this key and use it to validate a token that it received. 

### Token Types
There are several types of tokens that are provided by the Core BB. 
* **Access:** Access tokens are JWTs populated with information necessary to authorize access to resources throughout the system. 
  * **User:** A User Access Token can be generated through the user [Sign In Flow]() and [Refresh Flow](). These tokens provide full access to a user's data and therefore **MUST ONLY** be sent to other first-party Rokwire Building Blocks/services. 
  * **Scoped:** A Scoped Access Token may be generated to grant limited authorization to a specific third-party service through the user [Scoped Token Flow](). These tokens **MUST ONLY** be sent to the specified third-party service and other first-party Rokwire Building Blocks/services.
  * **Service:** Service Access Tokens can be generated through the [Service Token]() flow to allow services to authorize each other. 
* **Refresh:** Refresh tokens are opaque tokens that can be generated along with a [Login Session](#login-sessions) to enable applications to retrieve fresh access tokens without user interaction. Upon use, these tokens will be rotated and the new refresh token will be returned. These tokens **MUST ONLY** be sent to the Core BB. 
* **CSRF:** CSRF tokens are JWTs populated with the minimum information necessary to verify a match with the Access Token when accessing resources through a web application where CSRF prevention is a concern.


The standard token claims that will be available are as follows:
```go
type Claims struct {
	// Required Standard Claims: sub, aud, exp, iat
	jwt.StandardClaims
	OrgID         string `json:"org_id" validate:"required"`   
	AppID         string `json:"app_id"`                       
	SessionID     string `json:"session_id"`                   
	Purpose       string `json:"purpose" validate:"required"`  
	AuthType      string `json:"auth_type" validate:"required"`
	Permissions   string `json:"permissions"`  
	Scope         string `json:"scope"`        
	Anonymous     bool   `json:"anonymous"`    
	Authenticated bool   `json:"authenticated"`
	Service       bool   `json:"service"`    
	FirstParty    bool   `json:"first_party"`
	Admin         bool   `json:"admin"` 
	System        bool   `json:"system"`

	Name        string            `json:"name,omitempty"`
	Email       string            `json:"email,omitempty"`
	Phone       string            `json:"phone,omitempty"`

	ExternalIDs map[string]string `json:"external_ids,omitempty"`

	UID string `json:"uid,omitempty"`
}
```

### Standard Claims
The following standard JWT claims are used and guaranteed to be populated.
| Name    | Key | Type   | Description | 
|---------| ----|--------|-------------|
| Subject | sub | string | The unique identifier of the entity the token was issued for. This must be used as the entity's primary ID. This will be populated with the entity's [Account ID](). |
| Audience | aud | string (comma-separated) | An identifier for the intended recipient of the token. The "rokwire" audience is reserved and indicates that the token should be accepted by all first-party Rokwire services, such as Building Blocks. Otherwise, a specific [Service ID]() may be provided. The audience will be encoded as a comma-separated string in the case that the token is intended for use by multiple services. |
| Expiration Time | exp | [DateTime]() | The time after which the token is expired and no longer valid. This claim will be a datetime string encoded in the [RFC 3339 format](https://datatracker.ietf.org/doc/html/rfc3339). |
| Issued At | iat | [DateTime]() | The time at which the token was issued. This claim can be used to calculate the age of the token. It will be a datetime string encoded in the [RFC 3339 format](https://datatracker.ietf.org/doc/html/rfc3339). |

### Custom Claims
The following additional custom claims are available in the token. The "Required" field indicates whether or not the claim will always be specified in [Access Tokens](#token-types).
| Name    | Key | Type   | Required | Description | 
|---------| ----|--------|----------|-------------|
| Organization ID | org_id | string | false | The ID of the [Organization]() that the entity's account belongs to. This is the primary identifier used for multi-tenancy throughout the system. When storing or retrieving user data, this ID must be associated to maintain appropriate data isolation between system tenants. This claim may be empty for [Service Accounts]() if the account spans across all organizations. |
| Application ID | app_id | string | false | The ID of the [Application]() that the entity's account belongs to. This claim may be empty for [Service Accounts]() if the account spans across all applications. |
| Session ID | session_id | string | false | The ID of the [Login Session](#login-sessions) that was used to generate this token. This claim may be empty if the token is not associated with a login session.
| Purpose | purpose | string | true | The purpose of the token. This may either be "access" for [Access Tokens](#token-types) or "csrf" for [CSRF tokens](#token-types). |
| Auth Type | auth_type | string | true | The [Authentication Type](#authentication) used to generate this token/login session.
| Permissions | permissions | string (comma-separated) | false | A comma-separated string that lists the [Permissions](#permissions) granted to this entity within the specified application and organization. This claim may be empty if no permissions are granted. |
| Scope | scope | string (comma-separated) | false | A comma-separated string that lists the [Scopes](#scopes) that this token can be used to access. This claim may be empty if no scopes are granted. |
| Anonymous | anonymous | boolean | true | A flag indicating that the token was generated for an [Anonymous User](). In this case, the "sub" claim will contain the user's [Anonymous ID](#anonymous-flow) |
| Authenticated | authenticated | boolean | true | A flag indicating that this token was generated in response to an authentication request, as opposed to a refresh request. |
| Service | service | boolean | true | A flag indicating that this token was generated for a [Service Account](). |
| First-Party | first_party | boolean | true| A flag indicating that this token was generated for use by first-party services. If the "service" flag is set, this indicates that the service is a first-party service (eg. Building Block). Otherwise, this indicates that the token is a [Scoped Token](#token-types) for use by a third-party service. |
| Admin | admin | boolean | true | A flag indicating that this token was generated for an [Admin App]() user. |
| System | system | boolean | true | A flag indicating that this token was generated for a [System Admin](). |
| External IDs | external_ids | map (string : string) | false | An object containing user's [External IDs](). These IDs should only be used for the purpose of communicating with external systems. Internally the "sub" claim should be used to identify the user instead. |
| UID | uid | string | false | The user identifier associated with the specified Auth Type. For example, if the Auth Type is email, this will be the user's email address. |

### Personal Information Claims
Claims containing personal info on the user for display purposes. These claims **MUST NOT** be used as an identifier for the user or shared with any third-party entities.

| Name    | Key | Type   | Required | Description | 
|---------| ----|--------|----------|-------------|
| Name  | name | string | false | The user's preferred display name. |
| Email | email | string | false | The user's primary email address. |
| Phone | phone | string | false | The user's primary phone number. |

### Scopes
Scopes are the fundamental unit used to define what actions and resources an entity is authorized to access on behalf of a user. Scopes are structured in the following format `{service_id}:{resource}:{operation}` where:
* `service_id` - The [Service ID]() of the service that the scope applies to. Eg. the `core` Service ID indicates that this scope applies for the Core BB.
* `resource` - The resource that is covered by the scope. Eg. the `email` resource may indicate that this scope applies to the user's email address.
* `operation` - The operation that is permitted on the specified resource. Eg. the `read` operation may indicate that the scope authorizes read access.

Scopes are granted by a user to a service for to enable the service to provide them with some functionality in exchange for limited access to their data in the Rokwire ecosystem. They can do this through the [Scoped Token Flow]()

> **Note:** While [Permissions](#permissions) are used to define which administrative actions can be taken, scopes indicate what actions may be taken on a user's behalf. 

### Admin
Admin authorization is managed through the `permission`, `group`, and `role` concepts. Admin accounts may be assigned any combination of these elements to allow for flexible and easy management of privileges across the system. 

#### Permissions
The base unit of admin authorization in the Rokwire ecosystem is the `permission`. Permissions are defined and used by Rokwire services to authorize administrative actions. 

Permissions **must** be:
* **Unique** - Permissions should be globally unique throughout the system. Each permission must be associated with a single implementing service. Two services cannot define a permission with the same name.
* **Static** - The meaning of a permission should remain unchanged once it is defined. Removing access to resources or operations from a permission is likely to break existing workflows. Adding new resources or operations to a permission can result in users gaining more access than originally intended.
* **Global** - Permissions exist outside of the multi-tenancy model and are globally defined across all organizations and applications. This is because permissions are defined by the services and must be consistent throughout the system.
* **Grantable** - Each permission contains a list of approved `assigners`. Only admins with one of these `assigner` permissions will be allowed to grant the permission. 

Aside from the requirements listed above, the exact definition of a `permission` is up to the implementing service, however the following guidelines are recommended:

Permissions **should** be:
* **Specific** - Since permissions are the fundamental authorization unit, they should be defined for a very specific purpose. It is easy to manage multiple permissions once they are defined using `roles` and `groups`, but it will require code changes to split up a permission that was defined too broadly. Usually this will mean that each permission should be associated with a particular:
  * **Resource** -  Permissions should not be shared between endpoints that handle different components of the system. For example, the `/admin/roles` endpoint should have a separate permission from  the `/admin/groups` endpoint.
  * **Operation** - Separate permissions should be defined for read, write, and delete operations. For example, the `PUT` and `POST` operations for each endpoint should have a separate permission from the `GET` operation and the `DELETE` operation. A separate `all_` permission can be created to allow all operations to be performed (in addition to the separate `get_`, `update_`, `delete_` permissions) if all of the operations are commonly assigned together.
* **Descriptive** - Permission names should clearly and concisely describe the actions that they allow the user to take. For example, the permission to grant read access to the "roles" resource should be named `get_roles`.

Using the guidelines described above, the following permissions should be defined for the `/admin/roles` and `/admin/groups` endpoints should use the following permissions:
* `get_roles` - GET /admin/roles
* `update_roles` - PUT, POST /admin/roles
* `delete_roles`- DELETE /admin/roles
* `all_roles`- GET, PUT, POST, DELETE /admin/roles

* `get_groups` - GET /admin/groups
* `update_groups` - PUT, POST /admin/groups
* `delete_groups` - DELETE /admin/groups
* `all_groups`- GET, PUT, POST, DELETE /admin/groups

#### Roles
A `role` is a collection of permissions that can be created to easily assign and manage user access. It can be defined and managed per application, organization pair to enable certain users to perform a specific administrative job within that App/Org. Each role must be given a name and description that clearly conveys its intended purpose and use. Roles may be managed at the system level to prevent organization admins from modifying them.

#### Groups
A `group` is a collection of users that share the same roles and permissions. It can be defined and managed per application, organization pair to allow admins to easily view and manage users with similar responsibilities and privileges. Each group must be given a name that clearly conveys its intended purpose and use. Groups may be managed at the system level to prevent organization admins from modifying them.

## Auth Flows

### Sign In Flow
The most basic auth flow in the system is the Sign In Flow. This is the flow that users will take when establishing a new [Login Session](#login-sessions). To do so, the user must authenticate using an [Auth Type](#authentication) that has previously been associated with their account through the [/auth/login](https://api.rokwire.illinois.edu/core/doc/ui/index.html#/Services/post_services_auth_login) endpoint. The response of a successful authentication will contain the user's [Account]() information, an [Access Token](#token-types), and a [Refresh Token](#token-types) if enabled.

The Sign In Flow may complete unsuccessfully in several situations. If the provided credentials do not match with an existing account, the user must [Sign Up](#sign-up-flow) before they can login. If the user has not yet [Verified](#authentication) the auth type they attempted to use, they must do so before continuing. If the provided credentials are not valid, an authentication error will be returned.

### Sign Up Flow
When a new user would like to create an [Account]() for the first time, they must perfrom the Sign Up Flow. This will generate a new account record in the system and initiate [Verification](#authentication) if necessary. This flow is also initiated through the [/auth/login](https://api.rokwire.illinois.edu/core/doc/ui/index.html#/Services/post_services_auth_login) endpoint, however some additional parameters may be required when compared to the [Sign In Flow](#sign-in-flow) depending on the [Auth Type](#authentication).

Upon comlpeting the sign up request, the user must perform any necessary verification, then they will be able to follow the [Sign In Flow](#sign-in-flow) to login to the account and receive their access token.

If the provided credentials already match with an existing account, an error will be returned. 

### Refresh Flow
The Refresh Flow allows a client application to retrieve a new [Access Token](#token-types) once the current access token expires without any user interaction. This flow may be disabled for some [App Types](). If it is enabled, the client will receive a [Refresh Token](#token-types) along with the access token. To initiate the refresh flow, this refresh token is sent to the [/services/auth/refresh](https://api.rokwire.illinois.edu/core/doc/ui/index.html#/Services/post_services_auth_refresh) endpoint.

### Anonymous Flow
For applications that do not require user authentication to access some features, the Anonymous Flow can be supported. This flow allows users to receive [Access Token](#token-types) without creating an account or providing any personal data. For this flow a request can be made to the [/auth/login](https://api.rokwire.illinois.edu/core/doc/ui/index.html#/Services/post_services_auth_login) endpoint using the "anonymous" [Auth Type](#authentication). 

This request will return an Anonymous ID that can be stored in the client. When making future requests to login, this ID can be provided to maintain consistency.

**Warning:** This Anonymous ID is not verified or authenticated, so there is no guarantee that a given Anonymous ID will always be associated with the same user. There is also no guarantee that the same user will always have the same Anonymous ID. For example, clearning a device cache, reinstalling a client application, or using a new device could all result in a new Anonymous ID.

### Scoped Flow
The Scoped Flow is intended for users to authorize [Third-Party Services]() to access their data. In order to use this flow, the [Sign In Flow](#sign-in-flow) must be performed first to retrieve a [User Access Token](#token-types). This token can then be sent to the [/services/auth/authorize-service](https://api.rokwire.illinois.edu/core/doc/ui/index.html#/Services/post_services_auth_authorize_service) endpoint to authorize a specific service with specific [Scopes](#scopes) and receive a [Scoped Access Token](#token-types) that can be shared with that service. 

Upon receiving the Scoped Access Token, the service can then verify the token, then pass it along to other Rokwire Building Blocks to retrieve information about the user that has been approved. 

### Service Flow
To authorize requests between [Services](), the Service Flow can be used to generate a [Service Access Token](#token-types) for a [Service Account](). 

### Login Sessions