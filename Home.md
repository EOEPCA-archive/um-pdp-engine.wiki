# Getting started ⚡️

* ▶️ [Getting Started (this page)](#pdp-getting-started)
* ⏬ [Deploy and Configure the Policy Decision Point](Deploy-And-Configure-the-PDP)
* ⏬ [Chart Configuration](Chart-Configuration)
* ⏬ [Integration Guide](Integration-Guide)
* ⏬ [Policy Management](Policy-Management)
* ⏬ [Policy Language](Policy-Language)
* ⏬ [Terms and Conditions API](Terms-and-Conditions-API)
* ⏬ [Policy Checks](Policy-Checks)
* ⏬ [Policy Decision Endpoint API](Policy-Decision-Point-API)

# PDP Preparation

## Container

The PDP Service is packaged and delivered as a [Docker](https://docker.com) container.

You can either

👷‍♀️ [Build and deploy your own PDP Service](Deploy-And-Configure-the-PDP)

or

🚢 Use the [latest release version](https://github.com/EOEPCA/um-pdp-engine/releases) available on Docker Hub as [eoepca/um-pdp-engine:latest](https://hub.docker.com/r/eoepca/um-pdp-engine)

In this guide, we assume using a locally packaged Policy Decision Point (PDP) so we will refer to `um-pdp-engine:latest` as the docker image. Please substitute with your image tag.

## Pre-Requirements

The PDP service is a Platform-wide component that allows the Authorization Server to perform policy-based access control over Platform Resources, and allows Resource Owners, and Resource Servers to assign access polices to protect their Platform resources (endpoints, operations, offerings...).

The PDP is a self-standing XACML compliant service, but it is possible to provide configuration parameters pointing it towards:

* OIDC and UMA Endpoints (exposed by a Login Service), enabling authenticated and authorized access to a protected SCIM Endpoint. 
* SCIM Endpoints (exposed by a Login Service or End-User database component), enabling access to the End-User back-end of the Platform.

If you do not have these endpoints available, please follow the Login Service wiki to setup a dedicated instance.

> ⏭️ Next step: [Deploy and Configure the PDP](Deploy-And-Configure-the-PDP)
