* ⏬ [Getting Started](Home)
* ⏬ [Deploy and Configure the Policy Decision Point](Deploy-And-Configure-the-PDP)
* ⏬ [Chart Configuration](Chart-Configuration)
* ⏬ [Integration Guide](Integration-Guide)
* ⏬ [Policy Management](Policy-Management)
* ⏬ [Policy Language (this page)](Policy-Language)
* ▶️ [Terms and Conditions API (this page)](Terms-and-Conditions-API)
* ⏬ [Policy Checks](Policy-Checks)
* ⏬ [Policy Decision Endpoint API](Policy-Decision-Point-API)












The following Wiki page serves as an Integration Guide for Client Applications willing to utilize the policy protection platform for the policy decision point.

## Concepts and Approach

All endpoints described in this Integration Guide can be found in the following available discovery documents:

* OIDC Endpoints
```shell script
https://<HOSTNAME>/.well-known/openid-configuration
```
* UMA Endpoints: 
```shell script
https://<HOSTNAME>/.well-known/uma2-configuration
```

## Policy Operations Endpoint

In order to interact with policy operations for the PDP, it is mandatory to pass an Authenticated user to it by giving an ID_TOKEN.
The endponint will receive any REST request in order to insert, delete, update and fetch policies and some mandatory parameters such as:


### *Policies Endpoint*/policy

#### *Policies Endpoint* (GET): /policy

* Parameters:
>* headers: The response will be a json format so the Content-Type must be set to application/json and the Authorization must include an ID_TOKEN from the user

* Response:
>* 200: lists all policies filtered by ownership ID. Ownership ID is extracted from the OpenID Connect Token.

* Example:

```shell script
curl -XGET https://<HOSTNAME>/policy -H 'Content-Type: application/json, Authorization: Bearer <ID_TOKEN>'
```

#### *Policies Endpoint* (POST): /policy

* Parameters:
>* payload: JSON format with policy configuration as defined in [Policy Language](Policy-Language)
>* headers: The response will be a json format so the Content-Type must be set to application/json and the Authorization must include an ID_TOKEN from the user

* Response:
>* 200: JSON format with policy data
>* 401: Unauthorized
>* 404: Not found

* Example:

```shell script
curl -k -v -XPOST 'http://<DOMAIN>/policy/' -H 'Content-Type: application/json, Authorization: Bearer <OAuth access_token or JWT id_token>' -d '{"name":"NewPolicy","description":"Description for this new policy","config":{"resource_id":"6666666","action":"view","rules":[{"AND":[{"EQUAL":{"userName":"admin"}}]}]},"scopes":["oidc"]}'
```



### *Policies Endpoint*/policy/<policy_id>

#### *Policies Endpoint* (GET): /policy/<policy_id>

* Parameters:
>* headers: The response will be a json format so the Content-Type must be set to application/json and the Authorization must include an ID_TOKEN from the user

* Response:
>* 200: JSON format of the policy asked
>* 404: Policy not found

* Example:

Get by policy id:
```shell script
curl -k -v -XGET 'http://<DOMAIN>/policy/5f32f236ea1bacfddd396e97' -H 'Content-Type: application/json, Authorization: Bearer <ID_TOKEN>'
```
Get by corresponding resource id:
```shell script
curl -k -v -XGET 'http://<DOMAIN>/policy/5f339a1e8e8f28850cb2e6e7' -H 'Content-Type: application/json, Authorization: Bearer <ID_TOKEN>' -d '{"resource_id": "6666666"'
```

#### *Policies Endpoint* (PUT): /policies/<policy_id>
The policy specified will be updated with the content within the payload

* Parameters:
>* payload: JSON format with policy content
>* headers: The response will be a json format so the Content-Type must be set to application/json and the Authorization must include an ID_TOKEN from the user

* Response:
>* 200: JSON format with policy data
>* 401: Unauthorized
>* 404: Not found

* Example:

```shell script
curl -k -v -XPOST 'http://<DOMAIN>/policy/5f32f236ea1bacfddd396e97' -H 'Content-Type: application/json, Authorization: Bearer <OAuth access_token or JWT id_token>' -d '{"name":"NewPolicyChanged","description":"Description for this new policy changed","config":{"resource_id":"6666666","action":"view","rules":[{"AND":[{"EQUAL":{"userName":"admin"}}]}]},"scopes":["Authorized"]}'
```

#### *Policies Endpoint* (DELETE): /policies/<policy_id>

* Parameters:
>* headers: The response will be a json format so the Content-Type must be set to application/json and the Authorization must include an ID_TOKEN from the user

* Response:
>* 200: Policy deleted
>* 401: Unauthorized
>* 404: Not found

* Example:

```shell script
curl -k -v -XDELETE 'http://<DOMAIN>/policy/5f32f236ea1bacfddd396e97' -H 'Content-Type: application/json, Authorization: Bearer <ID_TOKEN>'
```
















GET|POST|PUT /terms/
GET: returns all terms & conditions (if any)
POST/PUT: Insert (or update if terms_id already exists) a term & condition, expects a json BODY like so:
{
    "terms_id": "<some-id-for-this-term-and-condition>",
    "terms_description": "<some-term-and-condition-description>"
}

GET|POST|PUT|DELETE /terms/<terms_id>
<terms_id> in this case is an ObjectID of a given term (that gets returned when a term and condition is created).
GET: Returns the term and condition
POST/PUT: Updates the term and condition, also expects a JSON body same as in /terms (see above)
DELETE: Deletes the term and condition










```python
{
  "name": "My Beautiful Policy",
  "description": "This is an ownership enforcement policy",
  "config": {
    "resource_id": "d290f1ee-6c54-4b01-90e6-288571188183",
    "action": "view",
    "rules": [
      { "AND": [ {"EQUAL": {"user_name" : user_name } }] }
    ]
  },
  "scopes": [
    "public",
    "myOtherAttr"
  ]
}
```



> ⏭️ Next step: [Policy Checks](Policy-Checks)