# Rheumatoid Arthritis vs Osteoarthritis in OMOP Data

HINF 5024 final project. The notebook [`HINF 5024 Final Project RA OA.ipynb`](HINF%205024%20Final%20Project%20RA%20OA.ipynb) uses a de-identified OMOP CDM database to test whether the RA and OA differences in our illness script show up in real patient data.

- **Cohort**: adults with RA (SNOMED 80809 and its descendants, at least 2 codes 30 or more days apart) or OA (80180 and its descendants). Patients with both are excluded.
- **Demographics and trends**: age, sex, and new patients per year.
- **Testing**: RF, anti-CCP, ESR and CRP within 90 days of the first diagnosis, plus hand, knee and hip X-rays.
- **Treatment**: methotrexate, other DMARDs, biologics, prednisone and NSAIDs, within 90 days and within 1 year.
- **Related conditions**: anemia, osteoporosis, obesity, falls, and knee or hip replacement.

The data cannot be shared, so only code and aggregate results are included. To run the notebook, replace `YOUR_SQL_SERVER` in the connection string.
