Welcome to the API-Gateway wiki!

1. Effective way to route to API's
2. Built on top of Spring WebFlux (Reactive Approach)
3. Match routes on any request attributes
4. Integrates with Discovery Client
5. Path Rewriting

# LoadBalancerClient Filter
If the URL has a lb scheme (e.g., lb://baeldung-service), it'll use the Spring Cloud LoadBalancerClient to resolve the name (i.e., baeldung-service) to an actual host and port.

Once the Actuator API is installed and configured, the gateway monitoring features can be visualized by accessing /gateway/ endpoint.