# The integrated disease surveillance and response (IDSR) way
## A three tiered classification system that turns on specimen collection and lab results
In the IDSR a three tiered classification system is used -- suspected, probable, confirmed:
* **Suspected case:** indicative clinical picture, that is, patient will have fewer or atypical clinical features without being a confirmed or a probable case.
* **Probable case:** clear clinical picture (meets the clinical case definition) that is, patient will have typical clinical features of the illness or is linked epidemiologically to a confirmed case, but a laboratory sample cannot be taken because the case is lost or dead or a sample has been taken but was not available for laboratory testing or was not viable for sufficient laboratory testing.
* **Confirmed case:** a suspected or confirmed case verified by laboratory analysis.

# The source data
The immediate case-based reporting form captures a suspected disease, presenting symptoms (that were added to the WHO CRF in many countries), some sample collection information, the test results (positive, negative) and a confirmation (or not) of the initial classification based on these lab results.

<img width="500" alt="image" src="https://github.com/jaygee-on-github/APHRC-LSHTM-IDSR-Project/assets/137520893/85ad402f-da51-464c-b0c3-5407c8a10b15">

The type of test performed is captured in a companion form called the IDSR case-based laboratory reporting form:

<img width="500" alt="image" src="https://github.com/jaygee-on-github/APHRC-LSHTM-IDSR-Project/assets/137520893/47588684-cec3-4af7-9ef0-ed4782f037a3">

Note that this form has two parts. One is completed by the referring health care worker and the other is completed by the lab. 

## Creating the synthetic source data
### Generating the "admission"
Synthetic data corresponding to a suspected disease and presenting symptoms was generated and captured as follows:

#### _The diagnosis and symptoms table_

<img width="576" alt="image" src="https://github.com/jaygee-on-github/The-APHRC-LSHTM-MUBAS-IDSR-Project/assets/137520893/8f328df1-8c7f-4251-959f-76807a585310">

### Generating specimen collection and lab results synthetic data
Synthetic data corresponding to each part of this form was generated and captured in two tables:

#### _The specimen table_

<img width="693" alt="image" src="https://github.com/jaygee-on-github/APHRC-LSHTM-IDSR-Project/assets/137520893/48a0e7f3-280a-4c4a-b21b-ad7153d1b7fa">

#### _The lab results table_

<img width="623" alt="image" src="https://github.com/jaygee-on-github/APHRC-LSHTM-IDSR-Project/assets/137520893/5aebfdce-8b92-46ed-be95-fa2821d1a3e6">

## Mapping the source data to OMOP (standardisation)
### Mapping the "admission"
The admission is mapped to one or more CONDITION_OCCURRENCEs, depending on whether presenting symptoms were captured or not. 

The CONDITION_OCCURRENCE corresponding to the suspected disease (COVID-19) has a condition_concept_id corresponding to "Suspected COVID-19" in ATHENA ([37311060](https://athena.ohdsi.org/search-terms/terms/37311060)). This is a concept from the SNOMED vocabulary. This CONDITION_OCCURRENCE has a condition_status_concept_id corresponding to "Admission diagnosis" in ATHENA ([32890](https://athena.ohdsi.org/search-terms/terms/32890)). This concept comes from the Condition Status vocabulary. This same CONDITION_OCCURRENCE takes a condition_type_concept_id in line with its "provenance" ([32809](https://athena.ohdsi.org/search-terms/terms/32809)). This is the concept for a "Case Report Form" in the Type Concept vocabulary. 

Alternatively, the condition_concept_id can be "At an increased risk to exposure by Severe acute respiratory system corona virus 2". See [below](https://github.com/jaygee-on-github/The-APHRC-LSHTM-MUBAS-IDSR-Project/wiki/A-patient-level-prediction-network-study-of-testing-practices-used-in-Integrated-Disease-Surveillance-and-Response-%28IDSR%29-systems-by-several-countries-in-the-Africa-region-during-the-pandemic/_edit#two-target-cohorts-and-four-outcome-cohorts) for details.

### Mapping the synthetic specimen and lab results source data to OMOP
The source specimen table was mapped to the OMOP CDM SPECIMEN and OBSERVATION tables. The source lab results table was mostly mapped to to the OMOP CDM MEASUREMENT table.

With MEASUREMENTs the best practice in the OMOP CDM is to use concepts from LOINC for the measurement_concept_id. The measurement_concept_id for first the PCR test and then the antigen test are as follows:

<img width="900" alt="image" src="https://github.com/jaygee-on-github/APHRC-LSHTM-IDSR-Project/assets/137520893/7f130244-7009-4f66-a326-e34ccee749c3">

<img width="900" alt="image" src="https://github.com/jaygee-on-github/APHRC-LSHTM-IDSR-Project/assets/137520893/2fc8ad59-c8c3-40a6-953f-541b134a2486">

The selection of these measurement_concept_ids was based on the following considerations:
* As a rule the at home rapid antigen test was not available early on in the pandemic. Instead there were sites (clinic, hospitals, commercial labs) that conducted PCR tests.
* On occasion these sites might conduct an antibody test.
* As a rule the PCR test was considered "the gold standard".
* As a rule nasal swabs were the source of both the PCR tests at first and then the rapid antigen test later. The occasional antibody test used blood.

Here is the measurement_concept_id for the occasional antibody test:

<img width="900" alt="image" src="https://github.com/jaygee-on-github/The-APHRC-LSHTM-MUBAS-IDSR-Project/assets/137520893/447e36be-97ba-44aa-9388-6e6f642e7ef6">


### Mapping the outcome
Recall that the outcome corresponds to whether the initial classification was "confirmed" or not. In the OMOP CDM this amounts to another CONDITION_OCCURRENCE. This one follows in time the admission CONDITION_OCCURRENCE(s). It has a condition_concept_id corresponding to "COVID_19" in ATHENA ([37311061](https://athena.ohdsi.org/search-terms/terms/37311061)). This concept comes from the SNOMED vocabulary. It subsumes many more specific COVID-19 related conditions, but not "Suspected COVID-19":

<img width="550" alt="image" src="https://github.com/jaygee-on-github/The-APHRC-LSHTM-MUBAS-IDSR-Project/assets/137520893/36664a63-03d8-4dce-8150-eb3649298b62">

The outcome CONDITION_OCCURRENCE also takes a condition_status_concept_id and a condition_type_concept_id. The condition_status_concept_id corresponds to "Confirmed Diagnosis" ([32893](https://athena.ohdsi.org/search-terms/terms/32893)). "Confirmed Diagnosis" is a concept in the Condition Status vocabulary. This CONDITION_OCCURRENCE takes a condition_type_concept_id in line with its "provenance" ([32809](https://athena.ohdsi.org/search-terms/terms/32809)). This is the concept for a "Case Report Form" in the Type Concept vocabulary. 

# Research questions and the protocol
Once the IDSR has been standardised, it can be used in support of one or more network observational studies. Each study has a research question and a protocol. In the context of OHDSI and its data analysis workbench, we develop a protocol to answer a research question by choosing and using one or more OHDSI [standardised analyses](https://ohdsi.github.io/TheBookOfOhdsi/StudySteps.html#standardized-analyses).

[Here](https://www.dropbox.com/scl/fi/wslnq1921vvbwwsjxhudy/PEACH-protocol.docx?rlkey=tvtfqrolsz7it8v5nbv6q92m1&dl=0) is the protocol

One research question we had in the protocol was how well did the IDSR do in the pandemic or, again, how useful was its three tiered classification system during a _**pandemic**_ as opposed to the _**epidemics**_ it may have been designed to surveil in the past? More specifically, what practices did countries follow when they confirmed COVID-19 cases during the pandemic with specimen collection and labs? And what were the predictors of those practices?

## Many analyses

To undertake this and other research questions in the protocol, we specified a set of analyses using the OHDSI ATLAS data analysis workbench:

### Descriptive Analysis of Two IDSR Populations
<img width="900" alt="Descriptive Analysis of Two IDSR Populations" src="https://github.com/jaygee-on-github/The-APHRC-LSHTM-MUBAS-IDSR-Project/assets/137520893/b2635182-bc16-4c66-be3a-71188230a21c">

For more on _**descriptive analysis**_ see [Cohort Characterization in ATLAS](https://ohdsi.github.io/TheBookOfOhdsi/Characterization.html#cohort-characterization-in-atlas) in **_The Book of OHDSI_**.

### Incidence Analysis of Two IDSR Populations
<img width="900" alt="Incidence Analysis of Two IDSR Populations" src="https://github.com/jaygee-on-github/The-APHRC-LSHTM-MUBAS-IDSR-Project/assets/137520893/67fc6002-d289-43db-9090-87f2a2fe90cb">

For more on _**incidence analysis**_ see [Incidence Analysis in ATLAS](https://ohdsi.github.io/TheBookOfOhdsi/Characterization.html#incidence-analysis-in-atlas) in **_The Book of OHDSI_**.

### Predictive analysis of suspected from symptoms that received antigen only testing
<img width="900" alt="Predictive analysis of suspected that received antigen only" src="https://github.com/jaygee-on-github/The-APHRC-LSHTM-MUBAS-IDSR-Project/assets/137520893/e8ca6b8f-9a22-43b3-9dc0-fab6c8f4d091">

For more on _**predictive analysis**_ see [Patient-Level Prediction](https://ohdsi.github.io/TheBookOfOhdsi/PatientLevelPrediction.html) in **_The Book of OHDSI_**.

### Predictive analysis of suspected from symptoms that received PCR only testing
<img width="900" alt="Predictive analysis of suspected that received pcr only" src="https://github.com/jaygee-on-github/The-APHRC-LSHTM-MUBAS-IDSR-Project/assets/137520893/e0882145-eb7f-4e32-8bc0-43610fd1cfbc">

Again, for more on _**predictive analysis**_ see [Patient-Level Prediction](https://ohdsi.github.io/TheBookOfOhdsi/PatientLevelPrediction.html) in **_The Book of OHDSI_**.

### Predictive analysis of suspected from symptoms that received antigen followed by PCR or antibody testing
<img width="900" alt="Predictive analysis of suspected that received antigen followed by pcr or antibody" src="https://github.com/jaygee-on-github/The-APHRC-LSHTM-MUBAS-IDSR-Project/assets/137520893/65720af3-faf7-489f-980b-5a8dbe86c0dc">

Again, for more on _**predictive analysis**_ see [Patient-Level Prediction](https://ohdsi.github.io/TheBookOfOhdsi/PatientLevelPrediction.html) in **_The Book of OHDSI_**.

### Predictive analysis of suspected from symptoms subsequently subject to one or more protocol errors
<img width="900" alt="Predictive analysis of suspected subsequently subject to one or more protocol errors" src="https://github.com/jaygee-on-github/The-APHRC-LSHTM-MUBAS-IDSR-Project/assets/137520893/56286805-24d1-4dbf-a3bc-a1c5bf185344">

Again, for more on _**predictive analysis**_ see [Patient-Level Prediction](https://ohdsi.github.io/TheBookOfOhdsi/PatientLevelPrediction.html) in **_The Book of OHDSI_**.

### Discussion
Human and machine readable versions of each analysis are stored in a GitHUB and referenced by a schema.org JSON-LD MedicalObservationalStudy shared with the MoHs of the several countries who are participating in the network study. Each MoH will run the same analysis with their own IDSR data.

<img width="550" alt="image" src="https://github.com/jaygee-on-github/The-APHRC-LSHTM-MUBAS-IDSR-Project/assets/137520893/4ba77175-ed35-4bbe-a854-dcd22be9cc19">


Here you can see a schema.org JSON-LD description of our [MedicalObservationalStudy](https://schema.org/MedicalObservationalStudy) and the protocol. This figure comes from the MedicalObservationalStudy upper model. The protocol includes some predictive analyses and the construction of some indicators. It is only partially instantiated. A profile individualizes the upper model so it can interface with a target workbench. The profile is not shown here. Currently, INSPIRE is in the process of completing a profile that goes with the OHDSI data analysis workbench. At the same time INSPIRE and the [I-DAIR](https://www.i-dair.org) data analysis workbench group are beginning a second profile in part to test if there are any gaps in the upper model and, in part, to grow the analysis capabilities of INSPIRE. See the ReadMe at [this GitHub](https://github.com/jaygee-on-github/INSPIRE-Domain-Model-for-Network-Cohort-Studies) for more details.

## Candidate covariates / predictors
ATLAS, OHDSI's data analysis workbench, has a standard set it uses in predictive analyses. Seemingly, they are more in line with the risk factors we are accustomed to encounter in clinical research like pre-existing conditions as opposed to conditions and risk factors we might include in population health research.

With this in mind we asked a couple of chatbots (Bard, ChatGPT) whether domain knowledge counts in the selection of predictors in a predictive analysis. Both chatbots thought there was an advantage in choosing predictors based on our domain knowledge. The reasoning seems to go like this:

* Taking a dragnet approach with covariates opens the door to the [curse of dimensionality](https://en.wikipedia.org/wiki/Curse_of_dimensionality), depending on the volume of the data.
* The curse of dimensionality can lead to [overfitting](https://en.wikipedia.org/wiki/Overfitting).

These considerations have led us to include some [social determinants of health](https://health.gov/healthypeople/priority-areas/social-determinants-health) (SDoH) as covariates. More specifically, we are including several UN Sustainable Development Goal (SDG) 3 indicators. Recall that the SDG 3 goal is to "ensure healthy lives and promote well-being for all at all ages". And recall that here are some indicators the UN computes periodically in connection with SDG 3:

<img width="546" alt="image" src="https://github.com/jaygee-on-github/The-APHRC-LSHTM-MUBAS-IDSR-Project/assets/137520893/bae9bf57-a5ad-49e7-aa2b-4e4f20c41142">

These and other UN SDG 3 indicators are _**place-based**_: they are calculated / disaggregated at subnational levels. Using a technique called _**spatiotemporal joins**_ through which time constrained place-based variables can be joined with person-level location history information from the OMOP CDM, OHDSI, in a new feature still in development, creates person-level EXPOSURE_OCCURRENCEs for analysis. In our protocol, we use these and other EXPOSURE_OCCURRENCEs as covariates. 

Note that it is INSPIRE's goal to create a battery of these and/or other SDoH indicators for use in population health research.

# Summary
<img width="792" alt="image" src="https://github.com/jaygee-on-github/The-APHRC-LSHTM-MUBAS-IDSR-Project/assets/137520893/a11e6c64-6034-49e3-ae69-75bd6cfd20d1">













