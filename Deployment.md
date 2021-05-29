**Blue-Green deployment**  
There will be 2 identical environments, one (say blue) will be serving customers/traffic and green is prepared with next version of SW. when it's ready, traffic will be switched from blue to green servers. if there is no issue green will server traffic else if there is a problem, as rollback option, traffic can be diverted back to blue servers.  

**Canary deployment**  
Canary is about deploying an application in small, incremental steps, and only to a small group of people. If things are fine gradually traffic will be increased. Gradual increase of traffic can be decided based on region/country, user genre or other parameters.  

**Blue-Green deployment v/s Canary deployment**  
In Blue-Green deployment, you need to have full set of additional servers to have S/W with newer release, so you can switch to others. Minimal application changes are required.  
In Canary deployment, you will take 1 or 2 servers out of LB, deploy new application & test by allowing few users to updated servers and if things are fine, gradually increase traffic.  
Also in Canary deployment, Usually new features supports toggle, after deployment, enable feature for few users and test and then gradually increase traffic.  


**Rolling deployment**  
it's like how we do deployment, server by server.

**A/B testing**  



