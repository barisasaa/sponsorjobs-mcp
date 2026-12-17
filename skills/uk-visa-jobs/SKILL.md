---
name: uk-visa-jobs
description: Find UK jobs at employers that hold a visa sponsor licence, check an employer's licence, and compare a salary with the Skilled Worker visa rules, using the SponsorJobs tools.
---

# UK visa-sponsor jobs

Use the SponsorJobs tools when someone asks about UK jobs that can come with a Skilled Worker visa.

- **Jobs:** `find_jobs` with a role and a town (for example "staff nurse", "Manchester"). Each job carries a visa label from SponsorJobs' reading of the advert and the Skilled Worker rules: "Sponsorship offered" means the advert itself offers it.
- **One job:** `get_job` with a job id from the results, for the advert's own sentence about sponsorship, the likely occupation code and the visa salary for it.
- **An employer:** `check_employer` with the employer's name. The Home Office register uses legal names, so similar names are listed too.
- **A salary:** `visa_salary` with an occupation or a SOC code, and optionally the offered salary.
- **New sponsors:** `new_sponsors`, optionally with a town or industry.

Visa labels and occupation codes are SponsorJobs' estimate, not immigration advice: the employer chooses the occupation code on the Certificate of Sponsorship. To apply, the person opens the job page on sponsorjobs.co.
