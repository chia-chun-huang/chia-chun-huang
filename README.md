# Hi, I'm Chia

I'm a Computer Science master's student at **Northeastern University** in Boston. Before grad school, I spent three years as a data engineer building data pipelines on AWS. I joined the master's program to deepen my skills in designing and building scalable, secure systems for big data processing and analysis. As more organizations collect data at scale and move their systems to the cloud, I'm strengthening my foundation in modern database design and cloud computing. I'm now looking for **2027 software and data engineering internships and co-ops**, especially in healthcare.

### Recent work
- **Prior Authorization AI Agent** · NU Launch Labs

  Our team built an AI agent that prepares prior-authorization requests for outpatient lower-back MRI, using synthetic patient data. An LLM extracts quoted evidence from the chart, code makes the recommendation, and a nurse reviews every result. I built the deterministic Python policy engine that serves as the decision step: it checks the evidence against the insurer's policy and recommends approve, needs more info, or deny, and missing evidence never leads to a denial. I also encoded the policy as a JSON rulebook (3 gates, 10 criteria, 72 evidence types) with its own JSON Schema, and built and tested an MCP server for it. The team's agent decided 43 of 47 unseen test cases correctly, and my engine matched an independent answer key on all 16 development cases.
  
  [View the team repo →](https://github.com/roh9031/PA---Agent)

- **Phinder** · Northeastern database course *(Private coursework)*

  Our team built a clinical-trial recruitment platform that matches volunteers to pharmaceutical studies by disease, age and genetic variants. Companies post recruitment requests, matching runs against a participant registry, and volunteers accept or decline, with a database trigger closing each request once it's filled. I built the Flask web app and its database layer, the stored procedures for diseases, drugs and indications, and the participant accept/decline flow, all on MySQL. 

- **Data Engineer** · Incedo, 2023–2026

  Built AWS data pipelines and a Snowflake/dbt warehouse, and migrated legacy workflows from Oracle to AWS.

### Tech
Python · SQL · Java · AWS · Snowflake ·  PostgreSQL · MySQL · dbt · Flask · Docker · Terraform

### Contact
[LinkedIn](https://www.linkedin.com/in/chia-chun-huang/) · huang.chiac@northeastern.edu
