# Job Market Skill-Demand Tracker (MySQL)

I'm a fresher looking for Data Analyst and MIS roles, and I kept wondering which tools I should learn first. So I collected 136 real job postings, put them in a MySQL database, and used SQL to find out what employers ask for.

## What the data looks like

- **136 postings:** 96 jobs and 40 internships
- **Roles:** Data Analyst, Business Analyst, MIS Executive, MIS Analyst, Power BI Analyst, Power BI Developer, Reporting Analyst
- **Sites:** Naukri, Indeed, HireDoor, Internshala, LinkedIn, Glassdoor, Foundit
- **Posted dates:** 20 Sep 2026 to 25 Dec 2026 (125 of the 136 postings showed a date)
- **Pay:** stored as yearly rupees. For internships I used the monthly stipend x 12. 23 postings did not list any pay, so those are left blank.
- **Skills I recorded for each posting:** MS Excel, SQL, Power BI, Python, VBA

I collected everything by hand into Excel first (`Job_Postings_Final.xlsx`), then loaded it into MySQL.

## How the database is built

```
jobs        (job_id, title, job_type, company, city, salary_min, salary_max,
             duration_months, source, posted_date)
skills      (skill_id, skill_name)
job_skills  (job_id, skill_id)
```

One job asks for several skills, and one skill is asked for by many jobs. So skills sit in their own table, and `job_skills` links the two.

## The 10 queries

| # | Question | SQL idea used |
|---|---|---|
| Q1 | Quick check of the data | COUNT, SUM with CASE WHEN, MIN / MAX |
| Q2 | How many skills does a typical posting ask for? | Subquery in FROM, GROUP BY |
| Q3 | Which skills are asked for together? | Self-join |
| Q4 | How many postings want Excel, SQL and Power BI all at once? | Subquery, HAVING |
| Q5 | Which job sites gave the most postings, and how often do they show pay? | CASE WHEN, SUM, GROUP BY |
| Q6 | How are job salaries spread out? | Subquery, CASE WHEN, COALESCE |
| Q7 | How many postings ask for SQL but not Power BI? | EXISTS / NOT EXISTS |
| Q8 | Average yearly pay by city (jobs only) | WHERE, HAVING, COALESCE, AVG |
| Q9 | How long are the internships and what do they pay per month? | AVG, GROUP BY |
| Q10 | What are the 10 best-paying jobs? | ORDER BY, LIMIT |

## What I found

- **Q1:** The data has 136 postings (96 jobs, 40 internships) posted between 20 Sep and 25 Dec 2026. 23 postings did not list pay.
- **Q2:** Most postings ask for two or three tools: 42 ask for two skills and 46 ask for three. 24 ask for four and 24 ask for just one.
- **Q3:** The most common pairs are Excel + SQL (75 postings), Excel + Power BI (74), and SQL + Power BI (73). Python goes with SQL most often (37 postings).
- **Q4:** 57 of the 136 postings (about 42%) ask for Excel, SQL and Power BI together.
- **Q5:** Naukri gave me the most postings (33). Internshala showed pay in every posting, HireDoor in 95% and Glassdoor in 93%, while LinkedIn (53%) and Foundit (33%) showed it least often.
- **Q6:** Of the 74 jobs that listed pay, 20 are under 3 LPA, 41 are between 3 and 5 LPA, and 13 are 5 LPA or above.
- **Q7:** 23 postings ask for SQL but not Power BI.
- **Q8:** By city, the average yearly pay for jobs is Noida 4.40 lakh (3 postings), Bangalore 4.21 lakh (9), Gurgaon 4.07 lakh (18), Delhi 3.69 lakh (10), Mumbai 3.51 lakh (9), Pune 3.47 lakh (5), Hyderabad 3.08 lakh (3), and Ahmedabad 2.88 lakh (3). Each city has only a few postings, so treat this as rough.
- **Q9:** 30 internships listed both a length and a stipend. 6 months is the most common length (13 internships). Most average stipends sit between about 13,000 and 17,500 a month, and I could not see a clear link between length and pay.
- **Q10:** The highest pay range is a Power BI Analyst role at Impelsys in Bangalore (7 to 9 lakh). Five of the top ten are Power BI roles. These are the tops of pay ranges, not typical pay.

## Query results

**Q1: Quick check of the data**

![Q1 data check](Queries/q1_data_check.png)

**Q2: How many skills does a posting ask for?**

![Q2 skills per posting](Queries/q2_skills_per_posting.png)

**Q3: Skills asked for together**

![Q3 skill pairs](Queries/q3_skill_pairs.png)

**Q4: Postings that want Excel, SQL and Power BI together**

![Q4 all three skills](Queries/q4_all_three.png)

**Q5: Job sites and how often they show pay**

![Q5 sites and pay](Queries/q5_sites_and_pay.png)

**Q6: Salary bands for jobs**

![Q6 salary bands](Queries/q6_salary_bands.png)

**Q7: SQL but not Power BI**

![Q7 SQL without Power BI](Queries/q7_sql_no_power_bi.png)

**Q8: Average yearly pay by city**

![Q8 pay by city](Queries/q8_average_pay.png)

**Q9: Internship length and stipend**

![Q9 internship length and stipend](Queries/q9_internship_length_stipend.png)

**Q10: Top 10 best-paying jobs**

![Q10 top paying jobs](Queries/q10_top_paying_jobs.png)

## How to run it

1. Install MySQL and MySQL Workbench.
2. Open `job_market_tracker.sql` in Workbench (File > Open SQL Script).
3. Run the whole script with the lightning-bolt button. It creates the `job_tracker` database, builds the three tables, loads the 136 postings and runs the queries.
4. To see one query on its own, click inside it and press Ctrl+Enter.

It works on MySQL 5.7 and 8.

## Limits of this project

- 136 postings over about fourteen weeks is a snapshot. It does not describe the whole job market.
- I only recorded five tools, so the results compare those tools only. Tools I did not record (for example Tableau) are not in the results.
- Pay averages use only postings that listed pay, and some city groups are small.
- I collected the postings by hand, so a few small entry mistakes are possible.

## Files

```
job-market-skill-tracker/
|-- README.md
|-- job_market_tracker.sql          tables, data and the queries
|-- job_postings.csv                the data, readable in the browser
|-- Job_Postings_Final.xlsx         my original Excel sheet
|-- Queries                         query results from MySQL Workbench
```

Ameek Singh Panesar
