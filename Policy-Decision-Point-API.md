* ⏬ [Getting Started](Home)
* ⏬ [Deploy and Configure the Policy Decision Point](Deploy-And-Configure-the-PDP)
* ⏬ [Chart Configuration](Chart-Configuration)
* ⏬ [Integration Guide](Integration-Guide)
* ⏬ [Policy Management](Policy-Management)
* ⏬ [Policy Language](Policy-Language)
* ⏬ [Terms and Conditions API](Terms-and-Conditions-API)
* ⏬ [Policy Checks](Policy-Checks)
* ▶️ [Policy Decision Endpoint API (this page)](Policy-Decision-Point-API)

The Policy Decision Point also exposes a Swagger UI solution to display the aforementioned policy endpoints.

This endpoint is available on: `http://<host>:<PDP NodePort>/swagger-ui/`

## Developer Notes
For this purpose, an existing python library in PyPI was used, [flask-swagger-ui](https://pypi.org/project/flask-swagger-ui/).

This library allows us to use a JSON file to build a Flask blueprint, which is then registered with the PDP Flask instance and exposed as an endpoint. JSON Template for blueprint is available [here](https://editor.swagger.io/).

The blueprint can be built with his code source:
```
swaggerui_blueprint = get_swaggerui_blueprint(
    SWAGGER_URL,                           # Desired endpoint
    API_URL,                               # Empty since this is specified in current spec file
    config={                               # Swagger UI config overrides
        'app_name': SWAGGER_APP_NAME,      # Desired page name for endpoint
        'spec': SWAGGER_SPEC               # Loaded JSON specification
    },
)
```