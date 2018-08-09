# Manual
This is the deScry user guide.
This guide will be updated as new features are added.

## Step-by-step
(will add saner names to the menus, for now, everything is named construct*)

### 1 Select data source
First, you are prompted with

`Select data source`

The options are:
* `constructCsvDat` : Read data from a csv file. If selected, you must specify a file path to read from.
* `constructDbDat` : Read from a .db file. Similarly, you must specify a path if you select this option.
* `constructQueryDat`: Read data from the internet, through the Montanus API.

#### Using the Montanus scraper:
When constructQueryDat is selected, you must enter the following data:
* `Please select source` : Select the website to query
* `Please enter query` : Specify the search pattern to use when querying the website.  

Queries are currently formatted like this:

`COUNTRY_STARTYEAR_ENDYEAR`

For example:

`colombia_1989_2018`

The query tells the scraper what to request from the selected source.
Queries with large timeframes will take quite a long time, as the Montanus scraper is very polite, and requests with a sizeable delay.

### 2 Select data pre-treatment
The next prompt asks you to

`Select data pre-treatment`

To classify text, different kinds of transformations are required, or can help the analysis.
DFI is currently equipped with a couple of transformers through the Able Glooming Pasture module, including a simple NER-script.

Transformations are not necessary for analysis, so you can skip this step if you have no reason to transform the data. To do this, simply select

`None`

### 3 Select analysis method

### Overview

Text analysis with deScry has three stages:
* data input
* data preparation
* data analysis

There are currently multiple options to choose from at each of these stages. The program uses a simple CLI (command line interface) menu system to recieve user input.

