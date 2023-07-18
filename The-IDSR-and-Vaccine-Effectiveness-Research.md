# Statement of the problem
In vaccine effectiveness research we might compare the incidence of a disease across three groups -- the fully vaccinated, the partially vaccinated and the unvaccinated.

However, the IDSR Immediate Case-based Reporting Form used in the African Region does not actually capture they type of vaccine a person received:

<img width="644" alt="image" src="https://github.com/jaygee-on-github/APHRC-LSHTM-IDSR-Project/assets/137520893/9db79af8-3555-465f-a23d-8bca32eb5c0e">

This is consequential when it comes to COVID-19 because, in principle, it is necessary to know not just the number of doses but also the vaccine type in order to determine if a vaccinated COVID-19 IDSR case is either fully or partially vaccinated based on the number of vaccine does received and the date of last vaccination.

# Methodology
Under the circumstances, we considered a couple of strategies.

In the first strategy we just assume someone is fully vaccinated if they have received two or more doses even though certain vaccines like Janssen COVID-19 Vaccine (Johnson & Johnson) are one-and-done.

In the second strategy it is possible to augment the IDSR with country-specific information provided by [COVAX](https://www.who.int/initiatives/act-accelerator/covax):

<img width="786" alt="image" src="https://github.com/jaygee-on-github/APHRC-LSHTM-IDSR-Project/assets/137520893/b498df19-01f8-43ac-9867-84e9e39c36ce">

_From [The COVAX Facility: Interim Distribution Forecast](https://www.who.int/docs/default-source/coronaviruse/act-accelerator/covax/covax-interim-distribution-forecast.pdf?sfvrsn=7889475d_5)_

Recall that [COVAX](https://www.afro.who.int/news/new-push-drive-africas-covid-19-vaccination) had a hand in procuring and distributing COVID-19 vaccine doses across the African region.

In a proof-of-concept [INSPIRE](https://aphrc.org/inspire/) adopted the second strategy.

# Implementation
INSPIRE is conducting a network study on COVID-19 vaccine effectiveness across several countries using OHDSI's OMOP CDM and its ATLAS data analysis workbench. OMOP wrangles source data int a standard format and the ATLAS data analysis workbench runs on top of OMOP. In this context INSPIRE is leveraging a type of population effect estimation OHDSI and ATLAS provides called the [cohort method design](https://ohdsi.github.io/TheBookOfOhdsi/PopulationLevelEstimation.html#CohortMethod). It is also referred to as an “[emulated clinical trial](https://www.hsph.harvard.edu/miguel-hernan/wp-content/uploads/sites/1268/2023/05/hernanrobins_WhatIf_14may23.pdf)”.

Here the so-called target cohort is fully vaccinated persons. In this research question there are two “comparator cohorts” — partially vaccinated persons and unvaccinated persons.

The outcome cohort are folks who measure COVID-19 in either saliva or blood after the “treatment”.

The way INSPIRE approaches study conduct is first to specify and test a study design using synthetic data. Next, working with our partners in the network study, we adjust the initial design so it will work with real data.

In this vaccine effectiveness research we first generate a source synthetic dataset based on the IDSR immediate case-based reporting form AND a COVAX Facility Interim Distribution Forecast. Next we ETL this synthetic dataset into an OMOP CDM instance. Then, we conduct an OHDSI population effect estimation study using its cohort method design. It is an emulated clinical trial.

## Mapping the source data into the OMOP CDM