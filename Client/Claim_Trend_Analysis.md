
# 1. Claim Trend Analysis 

This section gives you the details on how to perform or what output you will get as a result of the Claim Trend Analysis performed. 

## Table of Content <br>
1. [Users](#users)<br>
2. [Accessing the CTA](#accessing-the-claim-trend-analysis-module)<br>
3. [Claim Factors](#factors-on-which-the-claimn-trend-analysis-can-be-performed-are-enlisted) <br>
4. [Data Selection](#steps-to-select-data-for-analysis) <br>
5. Dashboard Charts & Tables <br>
   1. [Charts](#charts) 
   2. [Tables](#tables) 



## Users
This module is used by the following users with their respective credentials: 
1. Management
2. Claim Department Managers
3. Claim Analysts 
4. Business Analysts 

## Accessing the Claim Trend Analysis Module
Steps: 

1. Login to the **Hospital Optimization Solution** using the valid user credentials. The dashboard appears.
2. Select "Claim Trend Analysis Module. The "Claim Trend Analysis" dashbaord appears.

   ![Dashboard](/Images/CTA-Dashboard-fullview.png) <br>
   Figure1. Dashboard Overview

## Factors on which the Claimn Trend Analysis can be performed are enlisted: 
1. Service Date 
2. Hospital 
3. MDC 
4. Root DRUG 
5. DRG
6. CC/MCC 

[TOP](#table-of-content)

## Steps to Select Data for Analysis

1. Select the time duration for which you want to analyze the claim data using the date <br> 
 * **Service Date** Selector - Slide the start and end date circles to select the service duration for which the claim analyis is performed. 

    ![Dashboard](/Images/Date-selector.png)

2. The other factors which can be selected to filter the data for claim analysis are enlisted:  
    1. **Service Date** - Slide the selector to set the starting and ending date for the claims.  
    2. **Hospital** - The **Hospital** dropdown allows you to select the list of hospital that you want to add to the analysis. <br>
      ![Dashboard](/Images/Hospital%20Dropdown.png)

    3. **Major Diagnostic Category (MDC)** - The **MDC** dropdown allows you to select the major diagnostic category for which the claims are raised. <br>
       
       ![Dashboard](/Images/MDC%20drop%20down.png)

    4. **Root DRUG** - Root Drug dropdown allows you to pick the major classification of drugs used. <br>
         ![Dashboard](/Images/Root%20Drug.png)

    5. **DRG** - DRG dropdown shows the names of the actual drugs used. <br>
         ![Dashboard](/Images/DRG%20dd.png)

    6. **Comorbidity(CC)/ Major Complication and Comorbidity (MCC)** - CC/MCC shows yet the additional classificaiton of the complexity of the treatment provided. 
         <br>![Dashboard](/Images/cc-mcc-dd.png) 

3.User Selection: As and when the selection criteria changes the or chosen, the **User Selection** displays the combination of all the filters used to fix the data for analysis. 
4. Once the selection is fixed, the data on the dashboard reflects the necessary data using the charts and supportive table data on the page. 

[TOP](#table-of-content) 

## Analysis Data on the Dashboard 
This section shows all the charts and tables of data that are read live into the dashboard. Based on the factors selected the claim trend analyis are generated in different dashboard elements. These are discussed one by one as shown below. 

#### Common Actions on the Dashboard Features 
The following actions are common and can be performed on all those charts, tables that are published on the dashboard. 

![Dashboard](/Images/CommonActions.png)    

#### Slicing/ Drill Up or Down Data
You can do the following on the chart to view details in the following formats based on the parameters selected such as line service start date, month, and year. 

* _Data Drill Up_ - Data view in higher level of grouping. 
* _Data Drill Down_ - Data drilled down based on the year and service start date 
* _Data sliced_ by the following filters: 
    1. Year 
    2. Month 
    3. Line service start date 

As you drill down or up the data on the pie chart varies to reflect the data of the selected parameter. 


[TOP](#table-of-content) 

## CHARTS 

### Claims by MDC/DRUG: All 

![Dashboard](/Images/ch1.png) <br>
Figure 1. Claims by MDC/Drug

This pie chart shows all the claims for the selected duration based on the Major Diagnostic Category in which the treatments were provided and claims submitted or processed. It also gives the percentile of category of claims based on the major disease identified. It matches with the data found in the claims details grouped by the disease type. 


### Claims Trend by Length of Stay(LOS): All 
![Dashboard](/Images/ch-2.png) <br>
Figure. 2  Claims grouped by the Length of Stay(LOS)

This bar chart shows the claims based on the total number of days the patient stayed in the hospital premises to continue the treatment which are again plotted using the Average LOS for each Major Diagnostic Category identified and treated in the selected hospitals. 

### Claims Trend by Count: All 

![Dashboard](/Images/ch-3.png)<br>
Figure. 3 Claims Trend by Count 

This double-axis color coded stacked bar chart with reference points shows all count of all the claims received for the following categories: 

_Blank_ - Green colored bar 
<br>
_CC_ - Pale green  <br>
_CC/MCC_ - Wine 
<br>
_MCC_ - Yellow along with Amount Paid shown as the reference line.
<br> 

This chart also can be drilled down based on the daywise or monthwise amount paid using the drill up/down action buttons provided on the top of the chart. The current example shows   _monthwise_ drilled data for the selected time duration. 

![Dashboard](/Images/ch-4.png) <br>
Figure. 4 Claims Trend by LOS



### Claims by LOS: All 

![Dashboard](/Images/ch-6.png) <br>
Figure. 5 Claims Trend by LOS

This chart shows the data of the claims based on the Length of Stay in number of days or month for the entire duration selected. The drill up and drill down on this chart could also be performed. 


### Claims based on Patients Details 
These pie charts show sliced down data of patients based on the following factors: 

![Dashboard](/Images/ch-7.png) <br>
Figure. 6 Claims Based on Patient Details 

_Patients based on Admission Type_
<br>
_Patients based on Admission Source_
<br>
_Patients based on Status_
<br>

### Claims Frequency Type 
![Dashboard](/Images/CFT.png) <br>
Figure. 7 Claims Frequency Type

The Claims Frequency Type pie chart shows the different types of claims frequency. Based on the claim frequency and the severity based on it helps the insurance offerers to assess their risk. 

### Claims by DRG Type 
![Dashboard](/Images/CDRGTYPE.png) <br>
Figure. 8 Claims Drug Type

The claims based on the drug type enables the users to evaluate the utilization of drugs or impact of drugs that helps users understand what medications can be claimed successfully. 


### LOS Distribution DRG Type and Paid Amount 
![Dashboard](/Images/LOSDistribution%20DRGTypeand%20paidamt.png) <br>
Figure. 9 Claims LOS Distribution with Drug Type

The length of stay along with drug type impacts the claim amount and the amount paid to the patients via claim and hence it is considered an important factor to be observed. The distribution based chart shows the statistical measures such as the median of LOS and the drug type used. 


[TOP](#table-of-content) 

## TABLES

### Claim Details 
![Dashboard](/Images/claim-details.png) <br>
Figure. 10 Claims Details Table

This tabular representtion of the claim details provides the following details: 
For each of client, the MDC, the drug used, the claim id, patient id, the claim anount paid and the total charged amount along with service start and end date. It provides the total _Claim details_ for the selected parameters. 

### Revenue Details of Claim ID: All 

![Dashboard](/Images/Revenue%20details%20for%20claim%20-all.png) <br>
Figure.117 Revenue Details of the Claim

The tabular data on the revenue earned through claims based on the data selector factors included for the time period is provided. 

[TOP](#table-of-content) 
