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

* Marijuana related arrests
* Number of crimes committed concurrently / number of people who have uniquely committed a crime
* Dropped charges 
* % of people are actually convicted for different types of crimes
* Motor vehicle offense
* Percentage of crimes within categories where some crimes are expungable and some are not
* How long does it take from arrest to conviction
* Crimes now legal ex. marijuana
* % mistrial / dropped charges / plea deal

## Open Tasks
* Pennsylvania data - parse summary (files that are of the form MJ-*-summary.pdf) PDF files to extract the following structured data: Name, DOB, Aliases, Location, Docket #, Status (Open or Closed), Disp Event Date, Last Action Date, Statute, Grade, Description, Disposition, OTN (offense tracking #), Last Action, Processing status, Race, Gender
* Determine if we have enough PA data to draw meaningful insights. Perform an exploratory data analysis of the parsed PA data and determine whether the rates of crime are at the same rate as those reported at the summary level by the FBI; since, the basis of using PA data as a proxy for MA data is that the two states have comparable rates of crime per capita. If they are not, can we downsample such that they are representative? Do we have similar rates under 21 as Massachusetts? How do we determine whether someone only had one conviction if the summary files are cumulative? Look at the dataset as of now and work backwards?
* How do we find data for jurisdictions like Boston/Lawrence that are excluded from the CrimeSolv and FBI NIBRS data? For Boston (and BPS, state and MBTA police) we can get incident level data direct from the agency. (ask Sana)
* Combine FBI NIBRS dataset above with incident data collected for Boston, MBTA etc and run a similar analysis to [here](https://github.com/codeforboston/clean-slate/blob/master/analyses/data-expungement/%5BAnalysis%5D%20State%20proxy%20comparison.ipynb).
* Once the above research topics are marked by number of individuals impacted, focus on all those impacting > 10k. 

## Active Tasks
* Document NDOCH code and check them into Github repo
* Summarize NDOCH assumptions and takeaways and identify areas where assumptions are weak and need further analysis. 

Assumptions - NIBRS
1. Only 2018
2. Doesn’t cover all jurisdictions but included Boston + Lawrence
3. Historical data is missing Boston / Lawrence

Assumptions - PA Data
1. Only 2018
2. The data used is a random sampling of the entire data set. Unclear whether it has the same crime rates as disclosed by the FBI
3. Only Court of Common Pleas — is that a problem?
4. Crude mapping of PA crimes to MA expungeable list


* Translate assumptions to action items
* Fill in the Expungeable, Penalty Type, untruncated crime name columns in [policy-cjj](https://www.google.com/url?q=https://www.google.com/url?q%3Dhttps://docs.google.com/spreadsheets/d/1htKhxWtl3Rhhd2qnqqDHiN0qfJ64iUjU0Y6XNkNG8O8/edit?usp%253Dsharing%26amp;sa%3DD%26amp;ust%3D1570582217061000&sa=D&ust=1570582217097000&usg=AFQjCNFxgCcfSVsAsoCT6-aXcIH3ImoYlg) spreadsheet based on values in [master crime list](https://www.google.com/url?q=https://www.google.com/url?q%3Dhttps://www.dropbox.com/s/a63nbrf9r2pqwj2/Master%252520Crime%252520List%252520offense%252520with%252520Expunge%252520categories.xlsx?dl%253D0%26amp;sa%3DD%26amp;ust%3D1570582217061000&sa=D&ust=1570582217098000&usg=AFQjCNGo6LsVXtJ_r49AzRTEjMaFg2Ptxg).
* Investigate whether there is an identifier in NIBRS for individuals?
* Get instance-level data for MA that includes Boston, Lawrence, and other jurisdictions that are not included in NIBRS dataset.
* Address other items under research topics, open tasks, etc. above