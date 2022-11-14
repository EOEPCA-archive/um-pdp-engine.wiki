* ⏬ [Getting Started](Home)
* ⏬ [Deploy and Configure the Policy Decision Point](Deploy-And-Configure-the-PDP)
* ⏬ [Chart Configuration](Chart-Configuration)
* ⏬ [Integration Guide](Integration-Guide)
* ⏬ [Policy Management](Policy-Management)
* ⏬ [Policy Language (this page)](Policy-Language)
* ▶️ [Terms and Conditions API (this page)](Terms-and-Conditions-API)
* ⏬ [Policy Checks](Policy-Checks)
* ⏬ [Policy Decision Endpoint API](Policy-Decision-Point-API)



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