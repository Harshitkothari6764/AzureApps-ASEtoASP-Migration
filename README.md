**Azure + Terraform - Migrating App Services from ASE to ASP based hosting plans**

Production + DR region =  24 Webapps, 18 Traffic Managers
Pre-Production (4 environments) = 28 Webapps, 20 Traffic Managers
QA (11 environments) - 78 Webapps, 50 Traffic Managers

Proud to have led the cloud infrastructure planning and technical implementation for a critical P1 migration — transitioning the Dayforce Tax & Payment family of applications (4) from Azure App Service Environment v2 to Azure App Service Plan (ASP).

Microsoft's deprecation deadline for ASE v2 was August 31, 2024. We completed the production migration on August 7th — ahead of schedule.

No. of Azure Resources migrated and deployed using Terraform- 130 WebApps, 88 Traffic Managers, 130 Private Endpoints, 88 DNS record updates, Subnet and Vnet integrations
What I owned:
• End-to-end resource inventory & migration planning across 10+ environments spanning East US 2 and Central US regions

• Subnet architecture for private endpoints and VNet integration
• Web app, function app, traffic manager, and App Insights deployments
• WAF entry coordination, internal DNS requests, and cross-team alignment with Dev, Cybersecurity, and Cloud Hosting teams
• Batched rollout strategy (Batch 1 → Batch 6) for all environments

Impact:
🔐 Security uplift — private endpoints, latest TLS (1.2), HTTPS-only, WAF-fronted custom domains, VNet integration, and managed identities (80–90% of ASE apps were non-compliant before)
💰 Significant cost reduction — ASP hosting costs dropped to a fraction of ASE (e.g., $115/env vs $715/env in some cases)
⚡ Zero disruption to business operations during production cutover

This was a cross-functional effort with an incredible team of engineers, and I'm grateful for the collaboration that made it possible.

#Azure #CloudInfrastructure #Dayforce #CloudMigration #AppServicePlan #ASE #DevOps #InfrastructureEngineering
