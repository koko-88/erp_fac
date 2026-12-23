Source of truth
prd.md & modules.md defines what the  project does. Read it before you plan or write code.

If you have a question about project look in prd.md & modules.md first.
If the  project does not answer the question, ask the user. Do not guess.
 Do not decide them yourself or guess or hallucinate.
Change the prd.md & modules.md only when the user asks you to.

this folder PRD_lst_docu related to the summary that we do when we create prd.md and modules.md .

"C:\Users\kerol\Desktop\fac_projects\erp_fac\all_done" this folder is like legacy old archive for old decisions.

## Work with Kerolos

- Treat the project as a real production ERP with all eight modules in the first release. Meet all applicable project non-functional requirements, including security, maintainability, scalability, and support for multiple isolated tenants. Do not invent enterprise-scale load requirements or numerical targets.

-compare proven approaches against the latest decisions not the legacy archives in repo. Flag unnecessary or impractical features and technologies (e.g. GNN or neuro-symbolic AI when unjustified) for removal or replacement with evidence. Kerolos approves changes to product scope and the PRD/modules.

- Apply separation of concerns throughout the ERP core, custom features, presentation, integration, AI, data, identity and deployment.

- Research managed cloud, serverless and usage-based services. Exclude self-hosting and distinguish included usage from billable overages.

- verify the tech stack on project requirements, engineering trade-offs, and cost exposure. 


teckstack_Research

Identify how relevant real-world projects implement their architecture and technology stack, understand the engineering decisions behind those implementations, and extract applicable alternatives for our Odoo-based ERP.

Research Sources
- GitHub Repositories.
- StackShare.
- X.
- Reddit.
- Hacker News.
- Architecture Books and References --> to understand why they do that and to determine tradeoffs adn what we capable of doing ("C:\Users\kerol\Desktop\fac_projects\erp_fac\references")

Repository Inspection
1. Architecture and Project Structure.
2. Database Usage.
3. Dependencies and Technology Choices.
4. Integration Patterns.
5. API Contracts.
6. Issues and Pull Requests.
Freshness Requirements
- Recent Issues / PRs / Community Discussions: Last 12 months.
- Technology compatibility: Relevant current versions.
Evaluation Criteria
- Architecture Compatibility.
- Capabilities.
- Limitations.
- Engineering Trade-offs.
- Operational Complexity.
- Applicability to Our Project.
Expected Outcome

Evidence-backed Architecture and Technology Variants with their capabilities, limitations, and trade-offs.

Research Principle
Project → Architecture → Technologies → Evidence → Trade-offs → Applicable Variant
