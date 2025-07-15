The homelab-operator can handle ingresses and can act as a routing/loadbalancing entity.
This means that you can create configs that when the homelab-operator is accesses via a specific domain (lets say `dummy.test`), it can proxy-pass the request to a specified service.

For now this is implemented as a separate nginx service running in the same container.

## Future
- It's probably better if the separate nginx service is running in its separate container. This container can grab the latest config files from the main container via some endpoint or such. The main container may trigger an endpoint on this container to signal that configs have been updated. This container may serve several endpoints for diagnostics, that can be shown in the System state menu from the web UI.