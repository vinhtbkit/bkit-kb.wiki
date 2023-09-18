# Intro
### Key concepts
- Independent deployability
- Modeled around a business domain
- Owning their own states
- Size
```
A microservice should be as big as your head
```
- Flexibility: allow solving any problems we might face: org, tech, scale, robustness...
- Architecture and organization alignment


### Advantages
- Technology heterogeneity: using different techs inside each microservice -> pick the right tools for the job
- Robustness: 
  - Isolate the problematic service
- Scaling
- Ease of deployment:
  - Minor changes should not require redeployment of whole system
- Organizational alignment
- Compose-ability


### Pain points
- Dev experience
  - Local developer resources
- Technology overhead
  - Different technologies in each service
  - New terms introduced
- Cost
  - Resources: CPU /mem, licences,...
  - Learning curves
  - Not suitable for cost-reducing organizations
- Reporting
  - Difficult to gather information
  - Has to adopt new techniques
- Monitoring and troubleshooting
  - Tracking the problematic service
- Security
  - Information flows over network -> target of MitM attacks
- Testing
- Latency
- Data consistency

### Not for
- Brand new products or startups
  - Things are going to change quickly -> changes to service boundaries
- Organizations creating software that will be deployed and managed by their customers (don't have IT backgrounds)

### Good for
- Big teams
- SaaS applications: 247 operations, rolling changes are required
- Orgs looking to provide services to customers over a variety of new channels
