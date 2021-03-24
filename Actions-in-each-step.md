
# 01 RETRIEVE RECORDS FROM CDM


## [step 01_1]: create conceptset datasets (T2.1)
 **input**: tables EVENTS, MEDICINES, SURVEY_OBSERVATIONS, MEDICAL_OBSERVATIONS

**parameters** : OUTCOMES_conceptssets, COV_conceptssets, DRUGS_conceptssets, ConcePTION_CDM_tables, ConcePTION_CDM_codvar,,ConcePTION_CDM_datevar, ConcePTION_CDM_EAV_tables, ConcePTION_CDM_EAV_attributes_this_datasource, ConcePTION_CDM_coding_system_cols, person_id, date, concept_set_domains, concept_set_codes_our_study, concept_set_codes_our_study_excl. 

 **output**: concept set datasets, one per concept set, named after the concept set itself   (data model: it is a sequence of records from multiple tables of the Common Data Model) 

In this step the function [CreateConceptSetDatasets](https://github.com/ARS-toscana/CreateConceptSetDatasets/wiki) is used. The set of input tables are inspected and a group of datasets is created, each corresponding to a concept set. 
Each dataset contains the records of the input tables that match the corresponding concept set codes.

## [step 01_2]: create spells (T2.1)
 **input**: OBSERVATION_PERIODS

**parameters** : study_end, this_datasource_has_subpopulations, op_meanings_list_per_set, op_meaning_sets, subpopulations, op_meaning_sets_in_subpopulations

 **output**:  D3_output_spells_category   

In this step the function CreateSpells is used. It takes as input a dataset with multiple time windows per unit of observation (OBSERVATION_PERIODS). The output is a datasetof <i>spells</i>, i.e., disjoint periods of time.

## [step 01_3]: retrieve records from survey and all deaths from persons (T2.1)  
 **input**: PERSONS , all datasets starting with "SURVEY_ID", 

 **output**:   D3_events_COVID_registry, D3_events_DEATH 


# 02 COUNT CODES 

## [step 02]( ): count codes (T2.2)

 **input**: concept set datasets

**parameters** : concept_sets_of_our_study, concept_set_domains, study_years

 **output**: for each concept set XXX, for each year YYYY in the study period, a dataset named D4_XXXcode_countsYYYY  ([data model](https://github.com/IMI-ConcePTION/sample-script/wiki/Data-model-of-the-output#t2))  ([example]( ))

The output contains the distribution of codes in the concept set dataset, stratified per <i>meaning</i> of the record.

# 03 CREATE EXCLUSION CRITERIA

## [step 03]( ): create exclusion criteria (T2)

  **input**: PERSONS, D3_output_spells_category, D3_output_spells_overlap

  **parameters** : study_start, study_end, this_datasource_has_subpopulations

 **output**: D3_selection_criteria ([data model](https://github.com/IMI-ConcePTION/sample-script/wiki/Data-model-of-intermediate-datasets#t4)) ([example]( ))

This step creates for all persons in the common data model instance the study variables to be used as selection criteria.

# 04 APPLY EXCLUSION CRITERIA

## [step 04]( ): apply exclusion criteria (T3)
  **input**: D3_selection_criteria

 **output**: flowchart ([example]( )),  D4_study_population (data model) ([example]( ))

In this step the function CreateFlowchart is used: the selection criteria are applied and the study population is selected. A flochart is created as a byproduct.

# 05 CREATE STUDY VARIABLES

## [step 05_1](https://github.com/IMI-ConcePTION/sample-script/blob/main/p_steps/step_05_1_T2.2_components.R): components (T2.2)
  **input**: concept set datasets of outcomes (narrow and broad), D4_study_population

 **output**: for each outcome <i>OUTCOME</i>,  D3_events_<i>OUTCOME</i>_<i>TYPE</i> ([data model](https://github.com/IMI-ConcePTION/sample-script/wiki/Data-model-of-intermediate-datasets#t3)) ([example](https://github.com/IMI-ConcePTION/sample-script/blob/main/g_intermediate/D3_events_ANAPHYL_possible.RData)) and D3_components_<i>OUTCOME</i> ([data model](https://github.com/IMI-ConcePTION/sample-script/wiki/Data-model-of-intermediate-datasets#t2)) ([example](https://github.com/IMI-ConcePTION/sample-script/blob/main/g_intermediate/D3_components_ANAPHYL.RData)) 

In this step the function MergeFilterAndCollapse is used. All outcomes occurred to the persons in the study population during the study period or during lookback are listed. Moreover, components for narrow and broad concept sets, for HOSP and PC meanings, are created

## [step 05_2](https://github.com/IMI-ConcePTION/sample-script/blob/main/p_steps/step_05_2_T2.2_covariates.R): covariates (T2.2)

  **input**: D4_study_population, concept set datasets of covariates (plus the six concept sets of the three outcomes CAD, MYOCARD and HF which form the covariate CV): "CV","COVCANCER","COVCOPD","COVCKD","COVDIAB","COVOBES","COVSICKLE"

 **output**:  D3_study_population_covariates ([example](https://github.com/IMI-ConcePTION/sample-script/blob/main/g_intermediate/D3_study_population_covariates.RData))

In this step information on covariates are added through merge to the study population

## [step 05_3](https://github.com/IMI-ConcePTION/sample-script/blob/main/p_steps/step_05_3_T2.3_baseline_characteristics.R): baseline characteristics (T2.3)

  **input**: D4_study_population, D3_study_population_covariates

 **output**: D4_study_population_cov ([example](https://github.com/IMI-ConcePTION/sample-script/blob/main/g_output/D4_study_population_cov.RData))

In this step age and age band are computed and added to the D3_study_population_covariates dataset

## [step 05_4](https://github.com/IMI-ConcePTION/sample-script/blob/main/p_steps/step_05_4_T2.2_components_beyond_HOSP_and_PC.R): components beyond HOSP and PC (T2.2)

  **input**: D4_study_population, D3_events_ OUTCOME for each outcome, named OUTCOME

 **output**: D3_beyond_HOSP_PC_components_ OUTCOME ([data model](https://github.com/IMI-ConcePTION/sample-script/wiki/Data-model-of-intermediate-datasets#t2)) ([example](https://github.com/IMI-ConcePTION/sample-script/blob/main/g_export/D3_beyond_HOSP_PC_components_ANAPHYL.csv))

In this step outcomes are split in components, beyond those included in HOSP and PC that are involved in D3_components_ OUTCOME

## [step 05_5](https://github.com/IMI-ConcePTION/sample-script/blob/main/p_steps/step_05_5_T2.2_DP_at_baseline.R): drugs prescribed at baseline (T2.2)

  **input**: D4_study_population, concept set datasets in DRUGS_conceptssets ("CV", "COVCOPD", "COVCKD", "COVDIAB")

 **output**: D3_study_population_DP ([example](https://github.com/IMI-ConcePTION/sample-script/blob/main/g_intermediate/D3_study_population_DP.RData))

In this step for each subject in the study population a covariate for each drug proxy in DRUGS_conceptssets is created if there are at least 2 records during 365 days of lookback.

## [step 05_6](https://github.com/IMI-ConcePTION/sample-script/blob/main/p_steps/step_05_6_T2.3_ALL_covariates_at_baseline.R): ALL covariates at baseline (T2.3)

  **input**: D3_study_population_covariates, D3_study_population_DP

 **output**: D3_study_population_cov_ALL ([data model](https://github.com/IMI-ConcePTION/sample-script/wiki/Data-model-of-intermediate-datasets#t6)) ([example](https://github.com/IMI-ConcePTION/sample-script/blob/main/g_output/D3_study_population_cov_ALL.RData))

In this step the three input files are merged and for all covariates a binary variable is created, indicating whether the person has the chronic condition either because there is a record of diagnosis or because there are two records of drug use.


# 06 CREATE D4s

## [step 06_1](https://github.com/IMI-ConcePTION/sample-script/blob/main/p_steps/step_06_1_T3_aggregate_baseline_characteristics.R): aggregate baseline characteristics (T3)

 **input**: D4_study_population_cov, D3_study_population_cov_ALL

 **output**: D4_descriptive_dataset_covariates ([example](https://github.com/IMI-ConcePTION/sample-script/blob/main/g_output/D4_descriptive_dataset_covariate.RData)), D4_descriptive_dataset_age ([example](https://github.com/IMI-ConcePTION/sample-script/blob/main/g_output/D4_descriptive_dataset_age.RData)), D4_descriptive_dataset_ageband(0-19, 20-29, …,70-79, 80) ([example](https://github.com/IMI-ConcePTION/sample-script/blob/main/g_output/D4_descriptive_dataset_ageband.RData))

In this step 4 descriptive tables are produced, describing age ageband,year and covariates distribution.


## [step 06_2](https://github.com/IMI-ConcePTION/sample-script/blob/main/p_steps/step_06_2_T3_apply_component_strategy.R): apply component strategy (T3)

  **input**: for each outcome D3_components_ OUTCOME

 **output**: D4_algorithm_comparison_OUTCOME ([example](https://github.com/IMI-ConcePTION/sample-script/blob/main/g_output/D4_algorithm_comparison_ANAPHYL.RData))

In this step the function ApplyComponentStrategy is used. Component datasets and figures are created for each outcome


## [step 06_3](https://github.com/IMI-ConcePTION/sample-script/blob/main/p_steps/step_06_3_T3_create_events_all_outcomes.R): create events all outcomes (T3)

  **input**: D4_study_population

 **output**: list_outcomes_observed,D3_events_ALL_OUTCOMES

In this step a list containing all observed outcomes and a dataset with all outcomes are created.

## [step 06_4](https://github.com/IMI-ConcePTION/sample-script/blob/main/p_steps/step_06_4_T3_create_person_time.R): create person time (T3)

  **input**: D4_study_population,list_outcomes_observed,D3_events_ALL_OUTCOMES

 **output**: D4_persontime_ALL_OUTCOMES_year ([data model](https://github.com/IMI-ConcePTION/sample-script/wiki/Data-model-of-the-output#t7)) ([example](https://github.com/IMI-ConcePTION/sample-script/blob/main/g_export/D4_persontime_ALL_OUTCOMES_year.csv))

In this step the function [CountPersonTime](https://github.com/IMI-ConcePTION/CountPersonTime) is used. The output contains persontime and counts of all outcomes, measured both as narrow and as broad.

