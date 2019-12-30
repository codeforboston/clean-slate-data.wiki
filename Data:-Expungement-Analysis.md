## Introduction

Our current data efforts for the MA clean slate project are towards answering the following questions for our partners:

* How many people (under age 21) eligible for expungement today?
* How many people (under age 21) who are ineligible because they have a charge that is on the list of ineligible offenses (per section 100J)?
* How many people (under age 21) who have only one offense on their record?
* How many people (of any age) with marijuana possession charges?

## Primary Data sets

### [MA State Police CrimeSolv](https://masscrime.chs.state.ma.us/)

CrimeSOLV is crime data from police agencies in Massachusetts which report data to the Crime Reporting Unit in the format of the "National Incident Based Reporting System." The majority of police agencies now use this way of reporting their crime data. However, this is an incomplete data source (does not include all cities and towns, e.g. Boston) and cannot be considered state official statistics.

We can still run a preliminary [analysis](https://github.com/codeforboston/clean-slate/blob/master/analyses/data-expungement/%5BEDA%5D%20CrimeSolv%20arrest%20crime%20statistics.ipynb) of this data.

### [FBI NIBRS Data](https://crime-data-explorer.fr.cloud.gov/downloads-and-docs)

Incident-based data by state, summary data with estimates, and data on specific topics like assaults on law enforcement officers, hate crime, or human trafficking are available for download in CSV files. Data is also available via the Crime Data API access to UCR data. The Uniform Crime Reporting (UCR) Program provided updated data for 2017 on September 24, 2018.

### SRS

### State proxy

Can we use another state as a proxy for estimating the answers to the questions we are interested? If so, which state can we use? 

In order to answer this question, we look at FBI crime statistics to compare the crime rates for relevant categories and create a distance metric between each state and Massachusetts. Based on this [analysis](https://github.com/codeforboston/clean-slate/blob/master/analyses/data-expungement/%5BAnalysis%5D%20State%20proxy%20comparison.ipynb), Pennsylvania offers the closest match in terms of similarities in crime rates. 

The PA data can be found [here](https://ujsportal.pacourts.us/DocketSheets/CP.aspx) is actually charges and conviction data; so, this will not quite an apples to apples comparison to arrest data. 

## Other analyses / data work

### Mapping of the master crime list to NIBRS incident categories

### Analysis of the homogeneity of the FBI categories in the master crime list
Initial [analysis](https://github.com/bffcorianne/cfb_cleanslate_macrime/blob/master/master_crimes_list_analysis.md) of the master crime list by FBI category. 

## Other research topics

The above datasets are limiting in our estimates due to the following questions that we may not have explicit data for. However, we maybe able to apply some simple overlays on the numbers we get above to arrive at a more precise estimate. The following are sorted in a manner to prioritize items that have a higher impact to the overall counts: 

- How many marijuana related arrests were there that are now expungeable?
- What are the number or percentage of crimes committed concurrently / number of people who have uniquely committed a crime?
- What percent of arrests result in dropped charges?
- What are the actual conviction rates for different types of arrests? charges?
- What percent of crimes involve a motor vehicle offense?
- What percentage of crimes within FBI NIBRS categories contain crimes that are expungeable and some that are not?
- How long does it take from arrest to conviction?
- How many of the arrests/charges/convictions were for crimes that are now legal excluding marijuana?
- What percent of arrests/charges result in mistrial / dropped charges / plea deal?

## Open Tasks

All open tasks have been migrated to [Data Branch Issue Tracking Project](https://github.com/codeforboston/clean-slate/projects/1). Check there for an up-to-date view of current priorities.