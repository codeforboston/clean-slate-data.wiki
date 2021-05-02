# Introduction

Our current data efforts for the MA Clean Slate project are targeted towards understanding how many individuals are currently eligible for expungement of their criminal records, how many would become eligible after a waiting period, and how many would be eligible if the law were changed in various ways. Specific questions are articulated in this issue: https://github.com/codeforboston/clean-slate-data/issues/152

Check out this [preliminary report](https://docs.google.com/document/d/1MfE2AsP9QtskDyAIJ4tbhAlX7lD6OV0biYzqtNscoB8/edit?usp=sharing]) on our work to date -- data sets used, analysis conducted, and results. We continue to work to refine our method, further clean and understand the data, and to estimate the number eligible under a new set of eligibility criteria.

# Data Sets

## Prosecution Data

We have data from three District Attorneys offices in Massachusetts: Northwestern District, Middlesex District, and Suffolk District. Each data set contains charges (offenses), offense date, court location, disposition, and other information. Some datasets include information on individuals so that we can determine whether an individual was charged with multiple offenses; some do not. Each dataset also carries its own limitations. 
We can make the most credible estimates from the Northwestern data; however, this represents a very small share of the MA population overall, and may not be representative of the eastern portions of the state. 

See our [preliminary report](https://docs.google.com/document/d/1MfE2AsP9QtskDyAIJ4tbhAlX7lD6OV0biYzqtNscoB8/edit?usp=sharing]) for a more detailed description of these datasets, as well as limitations and summary statistics.

These datasets are stored in this repo under [data](https://github.com/codeforboston/clean-slate-data/tree/master/data). Documentation for the Middlesex DA data can be found on the [Middlesex DA website](https://www.middlesexda.com/public-information/pages/prosecution-data-and-statistics)

## Offense categories, expungement eligibility, Master Crime List

Certain offenses are never eligible for expungement, and disqualify an individual charged with that offense from any future expungement. Whether the offense was a felony or misdemeanor may determine eligibility at all, or the waiting period before an individual charged with that offense is eligible. To our knowledge, there are no perfect databases of all offenses, whether they are misdemeanor/felony, and whether the offense is ever eligible for expungement. 

We currently use the "Master Crime List" provided by our partner CfJJ. This includes a text-based description of the offense, the corresponding FBI crime category, and penalty type (misdemeanor/felony). CfJJ staff, in consultation with other legal experts, filled in columns indicating whether the offense is expungeable, and if not, why. This data set is stored:
* In its original form on [Drive](https://docs.google.com/spreadsheets/d/11iD3ilejUW28NE6DdUaUkkp3PoPauhCj/edit#gid=579055210)
* In the raw data folder here: https://github.com/codeforboston/clean-slate-data/blob/master/data/raw/ExpungeCategories.csv 

**Previous Data sets.** Prior to obtaining data from these districts, we worked with data from [MA State Police CrimeSolv](https://masscrime.chs.state.ma.us/) and [FBI NIBRS Data](https://crime-data-explorer.fr.cloud.gov/downloads-and-docs). This is no longer in active use on this project.

# Data Work

## Estimating the number of individuals eligible for expungement
We have estimated the number of individuals in each DA for which we have data who may be eligible for expungement now, or after a waiting period. We repeated this analysis under a variety of conditions based on potential changes to expungement law.
Results from this analysis can be found in our [preliminary report](https://docs.google.com/document/d/1MfE2AsP9QtskDyAIJ4tbhAlX7lD6OV0biYzqtNscoB8/edit?usp=sharing])

We are currently working on a revised set of questions based on new proposals for the crime bill.
Notes on what questions we are trying to answer, and what set of eligibility criteria we are using, are on the [Estimating the number of individuals eligible for expungement](https://github.com/codeforboston/clean-slate-data/wiki/Estimating-the-number-of-individuals-eligible-for-expungement) page of this wiki.

## Mapping prosecution data to offense categories and expungement eligibility
Each DA stores data slightly differently, and uses slightly different text descriptions of criminal charges/offenses. One would hope for an obvious mapping between prosecution data and offenses categories, as both boil down to violations of Massachusetts General Law, which can be referenced by Chapter, Section, and Paragraph. However, this does not uniquely identify all types of offenses. For example, within the same chapter, section, and paragraph, an offense may be committed with or without a weapon. This changes whether the offense is eligible for expungement.

Mapping from the original "Master Crime List" to the processed DA prosecution datasets, at least 25% of the offenses in the prosecution files were unmatched, or matched with two rows from the MCL. This required us to fill expungement eligibility by hand for many observations, and find ways to 'append' these to our Master Crime List.  

As we discovered new facets of the expungement rules, we realized we needed additional information and categorization about offenses. Our mapping from the original "Master Crime List" to the processed DA prosecution datasets -- and ultimately to the datasets used for analysis -- is currently a bit messy. We are working to streamline this, and are looking for more complete sources for a Master Crime List.

This work is described in the readme for the notebooks folder in this repo: (https://github.com/codeforboston/clean-slate-data/tree/master/notebooks)

## Previous work
### Analysis of the homogeneity of the FBI categories in the master crime list
Initial [analysis](https://github.com/bffcorianne/cfb_cleanslate_macrime/blob/master/master_crimes_list_analysis.md) of the master crime list by FBI category. 

### [Review transfers to superior court](https://github.com/codeforboston/clean-slate-data/blob/master/notebooks/transfer%20to%20superior%20court.ipynb)
This notebook uses the Northwestern DA data and attempts to identify when a charge might be transferred from District to Superior Court. This appears in the dataset as 2 rows for the same charge, with the same charge and offense date, but different courts and usually different dispositions. 
This could affect the analysis if this apparent duplication of records make it appear that someone has multiple charges within an incident, or makes them exceed the offense limit. While charges heard in Superior court are more serious than in District, many are still expungeable. This exploration determined there was not effect of disregarding these duplicates. However, this may need to be revisited for the updated analysis. 

# Research
To properly categorize charges as eligible for expungement or not, we need to understand more about criminal justice and data definitions. For example, we are working to understand which dispositions indicate someone has been found "guilty", and which indicate that the case has not yet truly closed.

Much of this work is better captured in our [Google Drive](https://drive.google.com/drive/folders/1jM-VepJWe7y6i1zwBib0F2jET0cEjnMl) folders than on this repo. 

## Open Tasks

Please join a weekly hack night for the most up to date discussion of current priorities and tasks. These datasets are messy, and context is required to get analysis right. 

# What to read next
See this page to review how we are [estimating the number of individuals eligible for expungement](https://github.com/codeforboston/clean-slate-data/wiki/Estimating-the-number-of-individuals-eligible-for-expungement) 