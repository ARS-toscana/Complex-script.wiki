All the steps are described in terms of input datasets, input parameters, and output datasets. The steps are labelled as T2.1, T2.2, T2.3, or T3, according to the definitions of Deliverable 7.5 of ConcePTION. Quality check steps (QC) are also executed.


# 01 RETRIEVE RECORDS FROM CDM


## [step 01_1]: create conceptset datasets (T2.1)
 **input**: tables EVENTS, MEDICINES, SURVEY_OBSERVATIONS, MEDICAL_OBSERVATIONS

**parameters** : OUTCOMES_conceptssets, COV_conceptssets, DRUGS_conceptssets, ConcePTION_CDM_tables, ConcePTION_CDM_codvar, ConcePTION_CDM_datevar, ConcePTION_CDM_EAV_tables, ConcePTION_CDM_EAV_attributes_this_datasource, ConcePTION_CDM_coding_system_cols, person_id, date, concept_set_domains, concept_set_codes_our_study, concept_set_codes_our_study_excl. 

 **output**: concept set datasets, one per concept set, named after the concept set itself   (data model: it is a sequence of records from multiple tables of the Common Data Model) 

In this step the function [CreateConceptSetDatasets](https://github.com/ARS-toscana/CreateConceptSetDatasets) is used. The set of input tables are inspected and a group of datasets is created, each corresponding to a concept set. 
Each dataset contains the records of the input tables that match the corresponding concept set codes.

## [step 01_2]: create spells (T2.1)
 **input**: OBSERVATION_PERIODS

**parameters**: study_end, this_datasource_has_subpopulations, op_meanings_list_per_set, op_meaning_sets, subpopulations, op_meaning_sets_in_subpopulations

 **output**:  D3_output_spells_category , output_spells_category_meaning_set (only if the datasource has subpopulations)

In this step the function [CreateSpells](https://github.com/ARS-toscana/CreateSpells) is used. It takes as input a dataset with multiple time windows per unit of observation (OBSERVATION_PERIODS). The output is a datasetof <i>spells</i>, i.e., disjoint periods of time.

## [step 01_3]: create dates from PERSONS (T2.1)  
 **input**: PERSONS , OBSERVATION_PERIODS 

 **output**:   D3_PERSONS, D3_events_DEATH

In this step birth date and date of death from PERSONS are fixed in case days or months are missing (they are not mandatory variables). Once PERSONS is corrected it is saved as D3_PERSONS. D3_events_DEATH is also created containing date of death

## [step 01_4]: create prompt and itemset datasets (T2.1)  
 **input**: SURVEY_ID, SURVEY_OBSERVATIONS
 
 **parameters**: ConcePTION_CDM_EAV_tables_retrieve, ConcePTION_CDM_datevar_retrieve, dateformat, study_variable_names, itemset_AVpair_our_study_this_datasource

 **output**:   prompt datasets and itemset datasets

In this step, the set of input tables are inspected and a group of datasets is created, each corresponding to a prompt or to a itemset. 
Each dataset contains the records of the input tables that match the corresponding prompt or itemset.

# 02 COUNT CODES 

## [step 02]: count codes (QC)

**input**: concept set datasets

**parameters** : concept_sets_of_our_study, concept_set_domains, study_years

 **output**: for each concept set XXX, for each year YYYY in the study period, a dataset named QC_code_counts_in_CDMinstanceXXXYYYY 

The output contains the distribution of codes in the concept set dataset, stratified per <i>meaning</i> of the record.

# 04 CREATE EXCLUSION CRITERIA

## [step 04]: create exclusion criteria (T2)

  **input**: PERSONS, D3_output_spells_category

  **parameters** : study_start, study_end, this_datasource_has_subpopulations

 **output**: D3_selection_criteria 

This step creates the study variables to be used as selection criteria for all persons in the common data model instance.

# 05 APPLY EXCLUSION CRITERIA

## [step 05]: apply exclusion criteria (T3)

  **input**: D3_selection_criteria

  **parameters** : this_datasource_has_subpopulations, subpopulations,

  **output**: flowchart,  D4_study_population (data model)

  **output parameters**: subpopulations_non_empty

In this step the function CreateFlowchart is used: the selection criteria are applied and the study population is selected. A flowchart is created as a byproduct.

# 06 CREATE STUDY VARIABLES

## [step 06_1]: components (T2.2)
  **input**: concept set datasets of outcomes (narrow and possible), D4_study_population, subpopulations_non_empty

  **parameters**: firstYearComponentAnalysis, secondYearComponentAnalysis, OUTCOME_events, this_datasource_has_subpopulations, date_format, datasources_with_specific_algorithms, exclude_meanings_from_OUTCOME

  **output**: for each outcome <i>OUTCOME</i>,  D3_events_<i>OUTCOME</i>_ <i>TYPE</i> and D3_components_<i>OUTCOME</i> 

In this step the function [MergeFilterAndCollapse](https://github.com/ARS-toscana/MergeFilterAndCollapse/wiki) is used. All outcomes occurred to the persons in the study population during the study period or during lookback are listed. Moreover, components are created for narrow and possible concept sets, for HOSP and PC meanings. Finally, datasource-tailored algorithms are implemented.

## [step 06_2] : create secondary components (T2.2)

**input**: concept set datasets involved in secondary components, D4_study_population

**parameters**: this_datasource_has_subpopulations, SECCOMPONENTS, concept_set_seccomp, rule_seccomp, distance_seccomp, direction_seccomp

**output**: for each secondary component SECCOMP, D3_eventsSecondary_<i>SECCOMP</i>.RData

## [step 06_3] : create events all outcomes (T2)

  **input**: D4_study_population, subpopulations_non_empty, D3_events_OUTCOME_narrow, D3_events_OUTCOME_possible, for all outcomes <i>OUTCOME</i>; conceptsets for CONTROL_events, D3_events_DEATH

  **parameters** : OUTCOMEnoCOVID, CONTROL_events, this_datasource_has_subpopulations

 **output**: list_outcomes_observed, D3_events_ALL_OUTCOMES

In this step a list containing all observed outcomes including control outcomes and excluding COVID, and a dataset is created, containing the first occurrence recorded during lookback or during study period of each outcome.

## [step 06_4] : code counts of first occurrence of outcomes in the study population (QC)

  **input**: D4_study_population, D3_events_ALL_OUTCOMES

  **parameters** : this_datasource_has_subpopulations, list_outcomes_observed_only_diagnosis

 **output**: QC_code_counts_in_study_population_<i>OUTCOME</i>_YYYY (exported to csv)

This step counts the codes occurring during each year of the study period of each outcome. Only the first occurrence of each person is included

## [step 06_5]: apply component strategy (QC)

 **input**: D4_study_population, D3_events_<i>OUTCOME</i>_<i>TYPE</i>

  **parameters** : this_datasource_has_subpopulations, firstYearComponentAnalysis, secondYearComponentAnalysis, OUTCOME_events, date_format, subpopulations_non_empty

  **output**: QC_all_components_<i>OUTCOME</i>

In this step outcomes are split in all possible components

## [step 06_6]: covariates at baseline (T2.2)

  **input**: D4_study_population, concept set datasets corresponding to COV_conceptssets, plus the six datasets corresponding to the concept sets of the three outcomes CAD, MYOCARD and HF, which are to be used in the covariate CV: "CV","COVCANCER","COVCOPD","COVCKD","COVDIAB","COVOBES","COVSICKLE"

  **parameters** : this_datasource_has_subpopulations, exclude_meaning_of_event, subpopulations_non_empty

  **output**:  D3_study_population_covariates 

In this step the diagnostic components of the risk factors are created as presence of a diagnostic code during lookback, and added to the study population

## [step 06_7]: Drug Proxy at baseline (T2.2)

  **input**: D4_study_population, concept set datasets in DRUGS_conceptssets ("CV", "COVCOPD", "COVCKD", "COVDIAB")

  **parameters** : this_datasource_has_subpopulations, DRUGS_conceptssets, subpopulations_non_empty,
 **output**: D3_study_population_DP  

In this step for each subject in the study population a the drug proxy component of each risk factor is created: there must be at least 2 records during 365 days of lookback.

## [step 06_8]: baseline characteristics (T2.3) 

  **input**: D4_study_population, D3_study_population_covariates, subpopulations_non_empty

  **parameters** : this_datasource_has_subpopulations

 **output**: D4_study_population_cov

In this step few simple covariates (age etc) are added to the study population.

## [step 06_9]: ALL covariates at baseline (T2.3)

  **input**: subpopulations_non_empty, D4_study_population, D4_study_population_cov, D3_study_population_DP

  **parameters** : this_datasource_has_subpopulations

 **output**: D3_study_population_cov_ALL 

In this step the diagnostic and the drug proxy component of each risk factor are merged into a composite OR, and added to the study population.


# 07 CREATE D4s

## [step 07_1] aggregate baseline characteristics (T3)

 **input**: D4_study_population_cov

  **parameters** : this_datasource_has_subpopulations,subpopulations_non_empty

 **output**: D4_descriptive_dataset_covariates , D4_descriptive_dataset_age, D4_descriptive_dataset_ageband(0-19, 20-29, …,70-79, 80) 

In this step 4 descriptive tables are produced, describing distribution of age, ageband, and year of entry.


## [step 07_2]: aggregate baseline covariates and DP (T3)

  **input**: D3_study_population_cov_ALL

  **parameters**: this_datasource_has_subpopulations, subpopulations_non_empty

 **output**: D4_descriptive_dataset_covariate_ALL

In this step descriptive statistics of the covariates are computed

## [step 07_3]: create person time (T3)

  **input**: D4_study_population, D3_events_ALL_OUTCOMES

  **parameters** : this_datasource_has_subpopulations, subpopulations_non_empty, list_outcomes_observed

 **output**: D4_persontime_ALL_OUTCOMES_year 

In this step the function [CountPersonTime](https://github.com/IMI-ConcePTION/CountPersonTime/wiki) is used. The output contains persontime and counts of all outcomes, measured both as narrow and as broad.


# 08 CREATE EXCLUSION CRITERIA FOR COPRIMARY C AND D (ONLY IF STUDY INCLUDES 2020)

## [step 08]: create exclusion criteria coprimary c and d (T2)

  **input**: PERSONS, OBSERVATION_PERIODS, D3_output_spells_category, subpopulations_non_empty

  **parameters** : this_datasource_has_subpopulations, study_end

 **output**: D3_selection_criteria_coprimary_c_d

In this step the exclusion criteria to select the study population for objectives coprimary c and d are computed

# 09 APPLY EXCLUSION CRITERIA FOR COPRIMARY C AND D (ONLY IF STUDY INCLUDES 2020)

## [step 09]: apply exclusion criteria coprimary c and d (T3)

  **input**: D3_selection_criteria_coprimary_c_d, subpopulations_non_empty

  **parameters** : this_datasource_has_subpopulations

 **output**: flowchart_objective_c ,  D4_study_population_coprimary_c, flowchart_objective_d,  D4_study_population_coprimary_d

In this step the study populations for objectives coprimary c and d are created

# 10 CREATE STUDY VARIABLES FOR COPRIMARY C AND D (ONLY IF STUDY INCLUDES 2020)

## [step 10_1]: covariates at baseline coprimary c and d (T2.1) 

  **input**: D4_study_population_coprimary_c, subpopulations_non_empty

  **parameters** : this_datasource_has_subpopulations

 **output**: D3_study_population_covariates_at_baseline_coprimary_c_d

In this step age at baseline is computed in the study populations for objectives coprimary c and d 

## [step 10_2]: Diagnosis at baseline coprimary c and d (T2.2)

  **input**: subpopulations_non_empty, D4_study_population_coprimary_c, concept set datasets of covariates (plus the six concept sets of the three outcomes CAD, MYOCARD and HF which form the covariate CV): "CV","COVCANCER","COVCOPD","COVHIV","COVCKD","COVDIAB","COVOBES","COVSICKLE"

  **parameters** : this_datasource_has_subpopulations

 **output**: D3_study_population_covariates_DX_coprimary_c_d

In this step, diagnoses of risk factors during lookback are retrieved for the study populations for objectives coprimary c and d 

## [step 10_3]: Drug proxy at baseline coprimary c and d (T2.2)

  **input**: D4_study_population_coprimary_c concept set datasets in DRUGS_conceptssets ("CV","COVCANCER","COVCOPD","COVHIV","COVCKD",
"COVDIAB","COVOBES","COVSICKLE","IMMUNOSUPPRESSANTS"), subpopulations_non_empty

  **parameters** : this_datasource_has_subpopulations, DRUGS_conceptssets

 **output**: D3_study_population_covariates_DP_coprimary_c_d

In this step use of drugs during lookback, proxy of risk factors, is retrieved for the study populations for objectives coprimary c and d 

## [step 10_4]: ALL at baseline (T2.3)

  **input**: D3_study_population_covariates_at_baseline_coprimary_c_d, D3_study_population_covariates_DX_coprimary_c_d, D3_study_population_covariates_DP_coprimary_c_d, subpopulations_non_empty

  **parameters** : this_datasource_has_subpopulations

  **output**: D3_study_population_covariates_ALL_coprimary_c_d

In this step, presence of risk factors at baseline is summarised from the previous two steps

## [step 10_5]: components for COVID severity (T2.2) 

  **input**:   D4_study_population_coprimary_c.RData, D3_events_COVID_narrow, D3_events_DEATH.RData, covid_registry, COVID_symptoms
  **parameters**: this_datasource_has_subpopulations, subpopulations_non_empty
  **output**:  D3_components_covid_severity

In this step, components to identify occurrence of covid and of its level of severity are computed based on the concept sets COVID_narrow, "COVIDSYMPTOM","ARD_narrow","ARD_possible", and 'MechanicalVent', and possibly on the records of covid registry, if available in the data source

## [step 10_6]: algorithms for COVID severity (T2.3) 

  **input**:   # input: D3_components_covid_severity.RData, D4_study_population_coprimary_c.RData

  **parameters**: this_datasource_has_subpopulations, subpopulations_non_empty

  **output**:  D3_algorithm_covid

In this step, the components created in the previous step are combined to obtain levels of covid severity

# 11 CREATE D4s FOR COPRIMARY C AND D (ONLY IF STUDY INCLUDES 2020)

## [step 11_1]:  aggregate baseline ALL (T3)

  **input**: D3_study_population_covariates_ALL_coprimary_c_d, subpopulations_non_empty

  **parameters** : this_datasource_has_subpopulations

 **output**:  D4_descriptive_dataset_covariate_ALL_coprimary_c, D4_descriptive_dataset_age_coprimary_c, D4_descriptive_dataset_ageband_coprimary_c,
#D4_descriptive_dataset_covariate_ALL_coprimary_d, D4_descriptive_dataset_age_coprimary_d, D4_descriptive_dataset_ageband_coprimary_d

## [step 11_2]: create person time coprimary c (T3)

  **input**: D4_study_population_coprimary_c, D3_algorithm_covid, list_outcomes_observed_COVID

  **parameters** : study_end, this_datasource_has_subpopulations, 

 **output**: D4_persontime_coprimary_c_month

## [step 11_3]: create person time coprimary d (T3)

  **input**: D4_study_population_coprimary_d, subpopulations_non_empty, D3_events_MISCC_narrow, D3_events_MISCC_possible

  **parameters** : this_datasource_has_subpopulations, study_end

 **output**: D4_persontime_coprimary_d_month

# 12 CREATE VARIABLES FOR SECONDARY D AND E

## [step 12_1]: create COVARIATE DX first date  (T2.2)

  **input**: D4_study_population, subpopulations_non_empty, concept set datasets of covariates (plus the six concept sets of the three outcomes CAD, MYOCARD and HF which form the covariate CV): "CV","COVCANCER","COVCOPD","COVHIV","COVCKD","COVDIAB","COVOBES","COVSICKLE"

  **parameters** : this_datasource_has_subpopulations

  **output**: D3_COVARIATE_DX_first_date

## [step 12_2]: create COVARIATE DP second date  (T2.2)

  **input**: D4_study_population, concept set datasets in DRUGS_conceptssets ("CV","COVCANCER","COVCOPD","COVHIV","COVCKD","COVDIAB","COVOBES","COVSICKLE",IMMUNOSUPPRESSANTS) , subpopulations_non_empty

  **parameters** : this_datasource_has_subpopulations, DRUGS_conceptssets

  **output**: D3_COVARIATE_DP_second_date

## [step 12_3]: create COVARIATE either DX or DP start date (T2.3)

  **input**:  D4_study_population, D3_COVARIATE_DX_first_date, D3_ COVARIATE_DP_second_date, subpopulations_non_empty.RData

  **parameters** : this_datasource_has_subpopulations

 **output**: D3_risk_factors

## [step 12_4]: create exclusion criteria secondary e  (T2) 

  **input**: PERSONS, D3_output_spells_category, D3_risk_factors, OBSERVATION_PERIODS, subpopulations_non_empty

  **parameters** : this_datasource_has_subpopulations, study_start, study_start

  **output**: D3_selection_criteria_secondary_e

# 13 APPLY EXCLUSION CRITERIA FOR SECONDARY E

## [step 13]: apply exclusion criteria secondary e (T3) 

  **input**: D3_selection_criteria_secondary_e, subpopulations_non_empty

  **parameters** : this_datasource_has_subpopulations

 **output**: D4_study_population_secondary_e

# 14 CREATE STUDY VARIABLES FOR SECONDARY E

## [step 14_1]: covariates at baseline (T2.1) 

  **input**: D4_study_population_secondary_e, subpopulations_non_empty

  **parameters** : this_datasource_has_subpopulations

 **output**: D3_study_population_covariates_at_baseline_secondary_e

## [step 14_2]: DX at baseline e (T2.2) 

  **input**: D4_study_population_secondary_e,subpopulations_non_empty, concept set datasets of covariates (plus the six concept sets of the three outcomes CAD, MYOCARD and HF which form the covariate CV): "CV","COVCANCER","COVCOPD","COVHIV","COVCKD","COVDIAB","COVOBES","COVSICKLE"

  **parameters** : this_datasource_has_subpopulations

 **output**: D3_study_population_covariates_DX_secondary_e

## [step 14_3]:  DP at baseline e (T2.2)

  **input**: D4_study_population_secondary_e,subpopulations_non_empty, concept set datasets in DRUGS_conceptssets ("CV","COVCANCER","COVCOPD","COVHIV","COVCKD","COVDIAB", "COVOBES", "COVSICKLE","IMMUNOSUPPRESSANTS")

  **parameters** : this_datasource_has_subpopulations, DRUGS_conceptssets

 **output**: D3_study_population_covariates_DP_secondary_e

## [step 14_4]:  ALL at baseline e (T2.3)

  **input**: D3_study_population_covariates_at_baseline_secondary_e, D3_study_population_covariates_DX_secondary_e, D3_study_population_covariates_DP_secondary_e

 **parameters** : this_datasource_has_subpopulations, subpopulations_non_empty

 **output**: D3_study_population_covariates_ALL_secondary_e

## [step 14_5]: presence at risk conditions year (T2.3)

  **input**: D4_study_population_secondary_e, D3_study_population_covariates_ALL_secondary_e, D3_risk_factors

  **parameters** : this_datasource_has_subpopulations, subpopulations_non_empty

 **output**: D3_presence_high_risk_medical_conditions

# 15 CREATE D4s FOR SECONDARY E

## [step 15_1]: aggregate baseline ALL e  (T3)

  **input**: D3_study_population_covariates_ALL_secondary_e

  **parameters** : this_datasource_has_subpopulations, subpopulations_non_empty

 **output**: D4_descriptive_dataset_covariate_ALL_secondary_e, D4_descriptive_dataset_age_ secondary_e, D4_descriptive_dataset_ageband_ secondary_e 

## [step 15_2]: create prevalence risk factors  (T3) 

  **input**: D3_presence_high_risk_medical_conditions

  **parameters** : this_datasource_has_subpopulations, study_years, subpopulations_non_empty

 **output**: D4_prevalence_high_risk_medical_conditions 


## [step 15_3]: create person time secondary e (T3)

  **input**: D4_study_population_secondary_e, list_outcomes_observed, D3_events_ALL_OUTCOMES

  **parameters** : study_years, this_datasource_has_subpopulations, subpopulations_non_empty

 **output**: D4_persontime_secondary_e_year 

# 16 CREATE T3s WITH LONG EXECUTION TIME

## [step 16_1]: create person time month (T3) 

  **input**: D4_study_population, D3_events_ALL_OUTCOMES

  **parameters** : this_datasource_has_subpopulations, study_years, study_end, list_outcomes_observed, subpopulations_non_empty


 **output**: D4_persontime_ALL_OUTCOMES_month

## [step 16_2]: create person time coprimary c week (T3) (ONLY IF STUDY INCLUDES 2020)

  **input**:  D4_study_population_coprimary_c, D3_algorithm_covid 

  **parameters** : this_datasource_has_subpopulations, list_outcomes_observed_COVID, subpopulations_non_empty

 **output**: D4_persontime_coprimary_c_week

