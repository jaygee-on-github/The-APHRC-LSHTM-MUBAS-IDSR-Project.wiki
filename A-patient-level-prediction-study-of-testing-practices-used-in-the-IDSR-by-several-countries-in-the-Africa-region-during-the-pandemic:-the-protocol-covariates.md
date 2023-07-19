# Background
## A three tiered classification system that turns on specimen collection and lab results
In the IDSR a three tiered classification system is used -- suspected, probable, confirmed:
* **Suspected case:** indicative clinical picture, that is, patient will have fewer or atypical clinical features without being a confirmed or a probable case.
* **Probable case:** clear clinical picture (meets the clinical case definition) that is, patient will have typical clinical features of the illness or is linked epidemiologically to a confirmed case, but a laboratory sample cannot be taken because the case is lost or dead or a sample has been taken but was not available for laboratory testing or was not viable for sufficient laboratory testing.
* **Confirmed case:** a suspected or confirmed case verified by laboratory analysis.

The immediate case-based reporting form captures the final classification together with some sample collection information and the lab results (positive, negative). 

<img width="421" alt="image" src="https://github.com/jaygee-on-github/APHRC-LSHTM-IDSR-Project/assets/137520893/85ad402f-da51-464c-b0c3-5407c8a10b15">

The type of test is captured in a companion form called the IDSR case-based laboratory reporting form:

<img width="421" alt="image" src="https://github.com/jaygee-on-github/APHRC-LSHTM-IDSR-Project/assets/137520893/47588684-cec3-4af7-9ef0-ed4782f037a3">

Note that this form has two parts. One is completed by the referring health care worker and the other is completed by the lab. 

## Generating specimen collection and lab results synthetic data
Synthetic data corresponding to each part of this form was generated and captured in two tables:

_The specimen table_

<img width="693" alt="image" src="https://github.com/jaygee-on-github/APHRC-LSHTM-IDSR-Project/assets/137520893/48a0e7f3-280a-4c4a-b21b-ad7153d1b7fa">

_The lab results table_

<img width="623" alt="image" src="https://github.com/jaygee-on-github/APHRC-LSHTM-IDSR-Project/assets/137520893/5aebfdce-8b92-46ed-be95-fa2821d1a3e6">

## Synthetic data generation rules for specimen collection and lab results
As a rule the at home rapid antigen test was not available early on in the pandemic. Instead there were sites   (clinic, hospitals, commercial labs) that conducted PCR tests.

On occasion these sites might conduct an antibody test.

As a rule the PCR test was considered "the gold standard".

As a rule nasal swabs were the source of both the PCR tests at first and then the rapid antigen test later. The occasional antibody test used blood.

## Mapping the synthetic specimen and lab results source data to OMOP
The source specimen table was mapped to the OMOP CDM SPECIMEN and OBSERVATION tables. The source lab results table was mostly mapped to to the OMOP CDM MEASUREMENT table.

With MEASUREMENTs the best practice in the OMOP CDM is to use concepts from LOINC for the measurement_concept_id. The measurement_concept_id for first the PCR test and then the antigen test are as follows:

<img width="1057" alt="image" src="https://github.com/jaygee-on-github/APHRC-LSHTM-IDSR-Project/assets/137520893/7f130244-7009-4f66-a326-e34ccee749c3">

<img width="1057" alt="image" src="https://github.com/jaygee-on-github/APHRC-LSHTM-IDSR-Project/assets/137520893/2fc8ad59-c8c3-40a6-953f-541b134a2486">

# Research questions
Using the IDSR framework, what practices did countries follow when they confirmed COVID-19 cases during the pandemic with specimen collection and labs? And what were the predictors of those practices?

## Two situations
As it turns out, the IDSR framework was employed in two situations -- the community and institutions. In the community a case was started when a person was suspected. On the other hand uncertain institutions like jails, schools and hospitals more or less everyone was suspected. In each of these situations here was a different target cohort. And for each target cohort, four outcome cohorts were possible -- PCR only, Antigen Only, Antigen followed by PCR or antibody testing and no follow up testing:

<img width="792" alt="image" src="https://github.com/jaygee-on-github/APHRC-LSHTM-IDSR-Project/assets/137520893/72f91477-3c10-4cd9-8782-097984cd2222">

## More on Target and Outcome Cohorts

## Candidate covariates / predictors











