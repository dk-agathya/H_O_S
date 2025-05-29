# Provider Comparison 
 This document aims at providing step-by-step guidance to compare the providers in every hospitl for their performance based on the number of patients they served as rendering provider, total count of paid patients, what drugs are used by them and the drug utilization trend, the patients re-admission in 7 days and within 30 days and claims obtained grouped by each provider ID.  This enables the hospital administrators or directors to visually gather knowledge on which provider is least/highest revenue makers. 

 ## Users 

 1. Hospital administrators & Executive members 
 2. Business Analysts 
 3. Data Scientists 

 The comparison among the providers in a chosen hospital are based on the follwoing factors: 

 1. Drug Major Category used 
 2. Major Diagnostic Category(MDC) and Drug Name 
 3. MDC wise Rendering Provider 
 4. Patients Readmission in 7 Days and 30 Days 
 5. Average Length of Stay of provider's patients
 6. Provider's Paid patients 
 7. Providers' Patient Count
 8. Providers Drug Utilization 
 9. Rendering Provider data comparison 
 10. Claim Details based on each provider ID. 

 ## Accessing the Provider Comparison Module 
 This section guides you with steps to login to the **Hospital Optimization Solution** and access the **Provider Comparison Module/ Dashboard**. 

 Steps 
  1. Login using the credentials provided to access the **Hospital Optimization Solution.** The Dashboard appears. 
  2. Under **Pages** click on the **Provider Comparison** module link. The **Provier Comparison** page appears. 

## Data Selection 
The following factors are important and are selected to populate the provider comparison data. 

1. **Hospital** - Select the hospital from the list of hospitals. **Note**: Only one hospital can be chosen at a time. 
2. **Date** - Year, Quarter, Month and Day. 
3. **Drug All** appears selected by default. 
4. **Drug based on MDC** is provided as a drop down where a group of medicines or individual medicines can be selected. 

Once the values are selected or provided, the respective values are populated onto all the dashboard features. 

## DRG: ALL 
This section gives the following details about the Drug categories: 
Charged $ - Total amount charged. 
Paid $ - The total amount paid is shown.  
Claims # - Total Number of Claims for the selected hospital and the duration selected. 
Patient # - Total number of patient ids are displayed.  
Provider # - The count of the total number of providers is shown here. 
RootDRG# - The count of root drugs is displayed. 
Average LOS - This shows the average number of days the patient stays in the hospital. 
Re-Admit 7D - The count of patients who were readmitted in the hospital in a matter of 7 days is displayed. 
Re-Admit 30D - The count of patients who were re-admitted in 30 days is shown here.  

## DRG DropDown 
This dropdown allows you to select the actual drug names from this list. You can choose ALL or select the drugs in specific. 

[Top](#data-selection) 

## Charts 
This section gives you all the charts used to analyze the provider comparison details. 

1. [MDC Wise Rendering Provider](#mdc-wise-rendering-provider)
2. [Provider's Avg LOS](#providers-avg-los)
3. [Provider's -7day Re-Admission](#providers--7day-re-admission)
4. [Provider's -30 Days Re-Admission](#providers--30-days-re-admission)
5. [Provider's - Paid/Patient ](#providers---paidpatient)
6. [Provider's Patient Count ](#providers-patient-count)
7. [Provider's Root DRG Count](#providers-root-drg-count)


### MDC Wise Rendering Provider

![PCA](/Images/PC-5.png)

The MDC wise rendering provider is the one who acts as the primary care taker for the patient. This person could be a doctor, a nurse or a Physiotherapist and so on. The patient's first service provider who diagnosed the patient for the an illness is called the rendering provider. This chart analyses the providers details based on the MDC worked on/ Specialization of the provider. 



### Provider's Avg LOS

![PCA](/Images/PC-7.png)

This chart provides details on the average Length of Stay (LOS) based details for each of the provider. 

### Provider's -7day Re-Admission

![PCA](/Images/PC-8.png) 

This chart provides the details on the patients who were re-admitted in the hospital in seven days duration from the first date of service. 

### Provider's -30 Days Re-Admission

![PCA](/Images/PC-9.png)

This chart provides the details on the patients who were re-admitted in the hospital in 30 days duration from the first date of service. 

### Provider's - Paid/Patient

![PCA](/Images/PC-10.png) 

This chart enlists the count of patients who paid to the provider while the treatment was provided. It gives the provider id, the payment done by the patient as the paid member and the amount paid using the bar chart.  

### Provider's Patient Count

![PCA](/Images/PC-11.png) 

This bar chart shows per rendering provider's patient count. 

### Provider's Root DRG Count

![PCA](/Images/PC-12.png)

This barchart shows the count of Root Drugs used by each provider. 

[Top](#data-selection) 

## Tables 
This section gives you tables that provide single-pane view of the providers: 


### Provider's Score Board

![PCA](/Images/PC-4.png)

The Provider's Score Board allows the user to compare the features of the rendering provider, the total number of patients, the Drugs used, amount paid, amount claimed, re-admission in 7 days and 30 days, patient count, patients who paid amount are listed in the table. It can be sorted in ascending and descending order to view the ranking or the score of the provider.  


### Rendering Provider Comparison 

![PCA](/Images/PC-14.png)

This table provides the list of all the providers with the individual data on the patient count, amount paid per patient, Average LOS per provider, 7 days re-admission count 
30 days re-admission count, count of MDC  and the count of root drug and the actual drugs used. 

### Claim Details 

![PCA](/Images/PC-16.png)

The claims obtained per provider along with patient details and the payment details are provided in this table. 

[Top](#data-selection)