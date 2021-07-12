# Error 1: Failed to get existing workspaces: containers.Client#ListBlobs: Failure responding to request: StatusCode=403 -- Original Error: autorest/azure: Service returned an error. Status=403 Code="AuthenticationFailed" Message="Server failed to authenticate the request. Make sure the value of Authorization header is formed correctly including the signature

To fix this error, run the following:

```bash
sudo hwclock -s
```

# Error 2: getting authenticated object ID: Error parsing json results from the Azure CLI: Error waiting for the Azure CLI: exit status 1: ERROR: Your access token has expired. Please renew it before submitting the request.

To fix this error, run the following:

```bash
az account get-access-token
```