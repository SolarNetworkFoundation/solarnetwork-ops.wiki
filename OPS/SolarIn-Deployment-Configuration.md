This document describes how SolarIn has been deployed on SNF infrastructure.

# Network routing

SolarIn is publicly accessible via the `in.solarnetwork.net` DNS name, which is managed in AWS Route
53. This name resolves to a Network Load Balancer, with listeners on two ports:

 1. `443` - the standard HTTPS port
 2. `11443` - a legacy non-standard port used for HTTPS

These listeners route the traffic to a SolarIn HTTPS Proxy layer in EC2. This proxy handles TLS
termination and then forwards the requests to the actual SolarIn App at a private DNS name
`solarin.solarnetwork`. The proxy forwards the required SolarNode client certificate as a HTTP
header and also handles HTTP WebSocket upgrade requests.

The entire flow can be visualised like this:

![SolarIn network routing diagram](images/ops/solarin-network-routing.png)
