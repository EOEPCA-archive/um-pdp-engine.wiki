* ⏬ [Getting Started](Home)
* ⏬ [Deploy and Configure the Policy Decision Point](Deploy-And-Configure-the-PDP)
* ▶️ [Policy Management](Policy-Management)
* ⏬ [Policy Language](Policy-Language)
* ⏬ [Policy Checks](Policy-Checks)
* ⏬ [Policy Decision Endpoint API](Policy-Decision-Point-API)

## Management Scripts

Operators and Administrators of PDP Instances can utilize helper tools available in PDP containers since release 0.3. This can be achieved by attaching to the PDP container (or pod if using Kubernetes) and using the following command:

```text
usage: management_tools [-h] [-u USER] [-r RESOURCE] [-p POLICY] [-a] action

Operational management of policies.

positional arguments:
  action                Operation to perform: list/remove

optional arguments:
  -h, --help            show this help message and exit
  -u USER, --user USER  Filter action by user ID
  -r RESOURCE, --resource RESOURCE
                        Filter action by resource ID
  -p POLICY, --policy POLICY
                        Filter action by Policy ID
  -a, --all             Apply action to all policies.
```

Examples of use are

```
kubectl exec <pod_name> -c pdp-engine -- management_tools list --all
docker exec -it <container_name> management_tools list --all
```

## Management through API

Policies can be managed, at this time, via two endpoints:
1. <um-pdp-engine>/policy
2. <um-pdp-engine>/<policy_id or ObjectId(policy_id)>

### <um-pdp-engine>/policy

Register Policy (PUT/POST):

`    curl -k -v -XPOST 'http://<DOMAIN>/policy/' -H 'Content-Type: application/json, Authorization: Bearer <OAuth access_token or JWT id_token>' -d '{"name":"NewPolicy","description":"Description for this new policy","config":{"resource_id":"6666666","action":"view","rules":[{"AND":[{"EQUAL":{"userName":"admin"}}]}]},"scopes":["oidc"]}'`

This will return te policy_id for the policy just created (i.e: 5f32f236ea1bacfddd396e97)

### <um-pdp-engine>/<policy_id or ObjectId(policy_id)>

* Update Policy (PUT/POST):

`curl -k -v -XPOST 'http://<DOMAIN>/policy/5f32f236ea1bacfddd396e97' -H 'Content-Type: application/json, Authorization: Bearer <OAuth access_token or JWT id_token>' -d '{"name":"NewPolicyChanged","description":"Description for this new policy changed","config":{"resource_id":"6666666","action":"view","rules":[{"AND":[{"EQUAL":{"userName":"admin"}}]}]},"scopes":["Authorized"]}'`

and

`curl -k -v -XPUT 'http://<DOMAIN>/policy/ObjectId(5f32f236ea1bacfddd396e97)' -H 'Content-Type: application/json, Authorization: Bearer <OAuth access_token or JWT id_token>' -d '{"name":"NewPolicyChanged","description":"Description for this new policy changed","config":{"resource_id":"6666666","action":"view","rules":[{"AND":[{"EQUAL":{"userName":"admin"}}]}]},"scopes":["Authorized"]}'`

* Get Policy (GET):

  By its _id:

    `curl -k -v -XGET 'http://<DOMAIN>/policy/5f32f236ea1bacfddd396e97' -H 'Content-Type: application/json, Authorization: Bearer <token>'`

  By its resource_id:

    `curl -k -v -XGET 'http://<DOMAIN>/policy/5f339a1e8e8f28850cb2e6e7' -H 'Content-Type: application/json, Authorization: Bearer <token>' -d '{"resource_id": "6666666"'`

* Delete Policy (DELETE):
  
    `curl -k -v -XDELETE 'http://<DOMAIN>/policy/5f32f236ea1bacfddd396e97' -H 'Content-Type: application/json, Authorization: Bearer <token>'`