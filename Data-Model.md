A ConcePTION script is composed of multiple steps. In each step, one or more datasets are required as input and one or more new datasets are produced as output. 
This page described the data models of such datasets. Datasets are divided into three groups: 

* [datasets to be exported](https://github.com/ARS-toscana/Complex-script/wiki/Data-Model#export_list)
* [main datasets](https://github.com/ARS-toscana/Complex-script/wiki/Data-Model#main_list)
* [functional datasets](https://github.com/ARS-toscana/Complex-script/wiki/Data-Model#functional_list)

## <a name="export_list"></a> Datasets to be exported
<br>

<ul>
<li>count codes for all concept sets: <a href="#t1_1">D4_<I>CONCEPTSET</i>code_counts<i>YEAR</i>.csv</a></li>
<li>flowchart: <a href="#t1_2">FlowChart.csv</a></li>
<li>study population: D4_study_population (not shared)</li>
<li>descriptive of the population
<ul>
    <li><a href="#t1_4">D4_descriptive_dataset_age.csv</a></li>
    <li><a href="#t1_5">D4_descriptive_dataset_ageband.csv</a></li>
    <li><a href="#t1_6">D4_descriptive_dataset_covariate.csv</a></li>
</ul>
<li>detailed comparison between some algorithms for outcomes: <a href="#t1_7">D4_algorithm_comparison_<i>OUTCOME</i>.csv</a></li>
<li>comparison among all meanings and concept sets of all outcomes: <a href="#t1_8">D3_beyond_HOSP_PC_components_<i>OUTCOME</i>.csv</a></li>
<li>person time and occurrence of outcomes: <a href="#t1_9">D4_persontime_ALL_OUTCOMES_year.csv</a></li>
</ul>

## <a name="main_list"></a> Main datasets
<br>

<ul>
<li><a href="#t2_2">D3_components_<i>OUTCOME</i>.RData</a></li>
<li><a href="#t2_2">D3_events_ALL_OUTCOMES.RData</a></li>
<li><a href="#t2_3">D3_selection_criteria.RData</a></li>
<li><a href="#t2_4">D3_study_population_covariates.RData</a></li>
<li><a href="#t2_5">D4_algorithm_comparison_<i>OUTCOMES</i>_intermediate.RData</a></li>
</ul>

## <a name="functional_list"></a> Functional datasets
<br>


<ul>
<li><a href="#t3_1">D3_events_<i>OUTCOME_TYPE</i>.RData</a></li>
<li><a href="#t3_2">D3_study_population_DP.RData</a></li>
</ul>


<br>
<br>
<br>
<a name="t1_1"></a><hr />
<br>
...
<br>
<br>
