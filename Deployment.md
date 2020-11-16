**Blue-Green deployment**  
There will be 2 identical environments, one (say blue) will be serving customers/traffic and green is prepared with next version of SW. when it's ready, traffic will be switched from blue to green servers. if there is no issue green will server traffic else if there is a problem, as rollback option, traffic can be diverted back to blue servers.  

**Canary deployment**  
Canary is about deploying an application in small, incremental steps, and only to a small group of people. If things are fine gradually traffic will be increased. Gradual increase of traffic can be decided based on region/country, user genre or other parameters.  

**Rolling deployment**  
it's like how we do deployment, server by server.

**A/B testing**  