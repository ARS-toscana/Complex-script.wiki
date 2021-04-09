## 01_parameters_program

In this parameter script the main parameters are set

- directories
- study start and end date
- data source-specific study start and entry date

Moreover, directories are created, functions are loaded, and metadata tables are copied in the export folder

## 02_parameters_CDM

In this parameter script the structure of the CDM is summarised, to allow the script to query the CDM for conceptsets and itemsets

## 03_concept_sets

In this parameter script the conceptsets are specified

## 04_itemsets

In this parameter script the itemsets are specified, and normally they are tailored to the data source.

## 05_subpopulations_restricting_meanings

In this parameter script the data sources with subpopulations are listed and characterised, so tha the script can analyse all their subpopulations

## 06_algorithms

In this parameter script some details of special algorithms are included, in particular those which are datasource-specific