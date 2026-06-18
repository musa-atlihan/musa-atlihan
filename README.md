<h1 align="center">Hey, I am Musa Atlihan</h1>

<p align="center">
  <strong>Data engineer focused on trustworthy warehouse systems.</strong>
</p>

<p align="center">
  Snowflake | dbt | Python | Airflow | Reconciliation | Data Quality
</p>

<p align="center">
  <a href="mailto:msatlihan@gmail.com">
    <img alt="Email" src="https://img.shields.io/badge/email-msatlihan%40gmail.com-111827?style=for-the-badge&logo=gmail&logoColor=white">
  </a>
  <a href="https://www.linkedin.com/in/musa-atlihan">
    <img alt="LinkedIn" src="https://img.shields.io/badge/linkedin-musa--atlihan-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white">
  </a>
  <a href="https://github.com/recon-labs/recon-core">
    <img alt="Recon Core" src="https://img.shields.io/badge/open_source-Recon_Core-24292F?style=for-the-badge&logo=github&logoColor=white">
  </a>
  <a href="https://musa-atlihan.github.io/">
    <img alt="Blog" src="https://img.shields.io/badge/blog-musa--atlihan.github.io-0F766E?style=for-the-badge&logo=githubpages&logoColor=white">
  </a>
</p>

<p align="center">
  <img alt="Snowflake" src="https://img.shields.io/badge/Snowflake-29B5E8?style=flat-square&logo=snowflake&logoColor=white">
  <img alt="dbt" src="https://img.shields.io/badge/dbt-FF694B?style=flat-square&logo=dbt&logoColor=white">
  <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white">
  <img alt="Apache Airflow" src="https://img.shields.io/badge/Airflow-017CEE?style=flat-square&logo=apacheairflow&logoColor=white">
  <img alt="AWS" src="https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white">
  <img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white">
</p>

---

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>I like building</h3>
      <ul>
        <li>Warehouse models that are easy to query, test, and explain</li>
        <li>dbt projects with clear contracts between raw, modeled, and analytics layers</li>
        <li>Reconciliation tools that make data drift visible before it becomes a surprise</li>
        <li>Small Python utilities that remove repetitive data engineering work</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>I care about</h3>
      <ul>
        <li>Stable schemas over clever one-off queries</li>
        <li>Validation close to the pipeline, not after the incident</li>
        <li>Lineage, assumptions, and edge cases that are written down</li>
        <li>Analytics models that BI users can trust without needing the backstory</li>
      </ul>
    </td>
  </tr>
</table>

## Building In Public

<table>
  <tr>
    <td width="24%" align="center" valign="middle">
      <a href="https://github.com/recon-labs/recon-core">
        <img src="https://raw.githubusercontent.com/recon-labs/recon-core/main/assets/recon-core-logo.png" alt="Recon Core logo" width="110">
      </a>
    </td>
    <td width="76%" valign="top">
      <h3>
        <a href="https://github.com/recon-labs/recon-core">Recon Core</a>
      </h3>
      <p>
        Open-source Reconciliation as Code framework for proving source-target data equivalence.
      </p>
      <p>
        I am building it around the idea that reconciliation should be versioned,
        readable, repeatable, and useful to engineers before a mismatch becomes
        an operational problem.
      </p>
      <p>
        <img alt="Status" src="https://img.shields.io/badge/status-pre--alpha-orange?style=flat-square">
        <img alt="Python" src="https://img.shields.io/badge/python-3.11%2B-blue?style=flat-square&logo=python&logoColor=white">
        <img alt="License" src="https://img.shields.io/badge/license-Apache--2.0-blue?style=flat-square">
      </p>
      <p>
        <a href="https://github.com/recon-labs/recon-core"><strong>Explore the repository -></strong></a>
      </p>
    </td>
  </tr>
</table>

Recon Core is shaped around practical warehouse problems:

- source-to-target comparisons
- CDC validation
- schema and row-count checks
- medallion-layer reconciliation
- data quality rules that can live next to code

## Writing

<p>
  <a href="https://musa-atlihan.github.io/blog/2026/06/17/reusable-regression-memory/">
    <strong>Beyond TDD: Giving Coding Agents Reusable Regression Memory</strong>
  </a><br>
  <sub>Agents, testing, and preserving why regressions matter.</sub>
</p>

<p>
  <a href="https://musa-atlihan.github.io/blog/2026/06/14/uber-data-quality-reliability-system/">
    <strong>How Uber Turns Data Quality Checks Into a Reliability System</strong>
  </a><br>
  <sub>Data quality as reliability, monitoring, and operational response.</sub>
</p>

<p>
  <a href="https://musa-atlihan.github.io/blog/2026/06/07/agent-os-agent-driven-development/">
    <strong>What I Learned Building an Agent OS for Agent-Driven Development</strong>
  </a><br>
  <sub>Project rules, ADRs, milestone gates, and human-in-the-loop workflows.</sub>
</p>

<p>
  <a href="https://musa-atlihan.github.io/">More posts on the blog -></a>
</p>

## How I Think About Data Work

```text
model the data clearly
make assumptions explicit
validate the boring cases
document the edge cases
keep the pipeline observable
```

The best data systems I have worked on were not the ones with the most moving parts. They were the ones where someone could open the model, read the tests, inspect the reconciliation result, and understand what the system believed to be true.

## Toolbox

| Area | Tools I reach for |
| --- | --- |
| Warehouse | Snowflake, SQL Server, PostgreSQL, MySQL, Oracle |
| Modeling | SQL, dimensional modeling, medallion layers, analytics schemas |
| Transformation | dbt Core, incremental models, macros, documentation |
| Orchestration | Apache Airflow, Snowflake Streams, Snowflake Tasks |
| Ingestion | AWS DMS, AWS S3, Snowpipe, Kafka, AWS Glue, PySpark |
| Quality | Reconciliation, CDC checks, schema parity, freshness, precision checks |
| Shipping | Python, Bash, Git, Docker, Kubernetes, ECS/Fargate, Terraform, CI/CD |

## Things I Keep Coming Back To

- How to make data quality checks useful enough that engineers actually keep them around.
- How to handle no-primary-key tables without pretending the problem is cleaner than it is.
- How to design Snowflake models that stay fast because the physical shape matches the access pattern.
- How to turn reconciliation from a spreadsheet ritual into something reviewable and repeatable.

## Background

I came into data engineering after studying statistical physics and simulation-heavy research problems. That still influences how I work: define the model, test the assumptions, make uncertainty visible, and keep the explanation simple enough to survive production pressure.

## Connect

<p>
  <a href="https://www.linkedin.com/in/musa-atlihan">LinkedIn</a> |
  <a href="mailto:msatlihan@gmail.com">Email</a> |
  <a href="https://musa-atlihan.github.io/">Blog</a> |
  <a href="https://github.com/recon-labs/recon-core">Recon Core</a>
</p>
