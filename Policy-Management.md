* ⏬ [Getting Started](Home)
* ⏬ [Deploy and Configure the Policy Decision Point](Deploy-And-Configure-the-PDP)
* ⏬ [Chart Configuration](Chart-Configuration)
* ⏬ [Integration Guide](Integration-Guide)
* ▶️ [Policy Management (this page)](Policy-Management)
* ⏬ [Policy Language](Policy-Language)
* ⏬ [Terms and Conditions API](Terms-and-Conditions-API)
* ⏬ [Policy Checks](Policy-Checks)
* ⏬ [Policy Decision Endpoint API](Policy-Decision-Point-API)

## Management Scripts

Operators and Administrators of PDP Instances can utilize helper tools available in PDP containers since release 0.3. This can be achieved by attaching to the PDP container (or pod if using Kubernetes) and using the following command:

```text
usage: management_tools [-h] [-u USER] [-r RESOURCE] [-p POLICY] [-a] [-d DIRECTORY] action

Operational management of policies.

positional arguments:
  action                Operation to perform: list/remove import/export

optional arguments:
  -h, --help            show this help message and exit
  -u USER, --user USER  Filter action by user ID
  -r RESOURCE, --resource RESOURCE
                        Filter action by resource ID
  -p POLICY, --policy POLICY
                        Filter action by Policy ID
  -d DIRECTORY, --directory DIRECTORY
                        Import/export to specified directory
  -a, --all             Apply action to all policies.
```

Examples of use are

```
kubectl exec <pod_name> -c pdp-engine -- management_tools list --all
docker exec -it <container_name> management_tools list --all
```



> ⏭️ Next step: [Policy Language](Policy-Language)