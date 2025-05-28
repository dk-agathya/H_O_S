# Patient Demographic Analysis 
  
  This user manual gives you step-by-step instuctions to use the Patient Demographics Analysis module to analyze the patients data based on their primary care takers, primary diagnosis for which they are treated . It helps any user to get insights into the patient populationp. 

  ## Users 
  The following people may be the users of this module with right access permissios and authentication. 
   1. Data Scientists 
   2. Demographics Analysts 
   3. Hospital Administrators 


  ## Accessing the Module 
  Steps 
  1. Login using the credentials provided to access the **Hospital Optimization Solution.** The Dashboard appears. 
  2. Under **Pages** click on the **Patient Demographcis Analysis** module link. The **Patient Demographics Analysis** page appears. 

 ![PDA](/Images/1-Dashboard.png )  
  
  ## Data Selection 
  The following factors can be choosen to populate the required patients' data on the dashboard.

  1. **Service Date** - Use the slider to select the time duration. 
  2. **Primary Care Provider** - From the dropdown, select the primary care providers who should be added for the analysis. 
  3. **Gender** - From the Gender dropdown, choose the options to add in the analysis. 
  4. **Primary Diagnosis** - From the Primary Diagnosis dropdown, select those diagnosis that are to be added in the analysis. 
  5. **Age Group** - From the Age Group dropdown, select the applicable user age group that are to be included in the analysis. 

  All these factors are provided as drop downs to either select all or choose the respetive values to analyze. 
  
  For example, if you need to choose only the female patients above the age of 50 then you have to select these two factors to analyse the critical health issues that they are diagnosed for. 
  In the current scenario, the service duration is selected for a period of six months. 

  As soon as the selection is made, the data gets populted and ready for the analysis. 
  
  ## Sections of the Dashboard

  ### Service Date 

   As the first step, select the service date by moving the slider to the start date and end date. 

   ![Date selector](/Images/12-PDAdateseelctor.png)   
    
   In this example, the period selected is January 2020 till July 2021. 

   Along with this, the other factors or filters to select date are chosen as disussed in [data selection](#data-selection) section. 


### The Summary Section
  
   The summary section on the **Patient Demographic Analysis** page provides the following details summarized for a quick overall view. 

   ![Summary PDA](/Images/13-PDAsummary.png)    

 
  1. **Patients** - It shows the total number of patients selected for the chosen time duration. 
  2. **Male** - It shows the count of male patients. 
  3. **Female** - It shows the count of the female patients. 
  4. **Average Age** - Average age of the selected age group considered for the study. 
  5. **Claims** - Shows the total number of claims found for the selected data. 
  6. **Providers** - Shows the count of providers who served these patients considered for the study.   

### Charts 
  The list of charts available are enlisted. 

  1. [Patient Services](#patient-services)
  2. [Patients by Age Group](#patient-by-age-group)
  3. [Patients by Primary Diagnosis](#patient-by-primary-diagnosis)
  4. [Patients by Facility Type](#patient-by-facility-type)
  5. [Patients by Rendering Provider](#patients-by-rendering-provider)


   #### Patient Services 
   This bar chart discusses the number of patients who availed the health care services are listed based on service date. The data can be grouped up or drilled down to monthwise and quarterwise details. 

 ![Summary PDA](/Images/1-PDA-Patient%20Services.png)   


#### Patient By Age Group and Gender
   This color coded stacked bar chart discusses the diversification of patients based on the age group and their gender. 


   ![Summary PDA](/Images/2-PDAAgeGroupand%20Gender.png) 

#### Patient by Primary Diagnosis
   This pie chart shows the data of patients based on the primary diagnosis they started with the providers. It also shows the percentile of patients out of the total with different color codes for the list of diagnosis provided by the hospital/ the provider. 

![Summary PDA](/Images/3-Patients_Primary_Diagnosis.png)   


  [Top](#charts)

#### Patient by Facility Type

   This pie chart discusses the percentile of patients arriving from various types of facilities available. A few examples of the facility type is shown below: 
   1. Office
   2. Independent Laboratory 
   3. Inpatient Hospital 
   4. Emergency Room  and much more. 

  ![Summary PDA](/Images/4-PBFT.png)   

 #### Patients by Rendering Provider 
   This chart discusses the patients details grouped by the primary health care provider who is technically called the _Rendering Provider_. 

   ![Summary PDA](/Images/14-PBRP.png)  

### Maps 

  This section enlists the Geo map of the patients location who are coinsidered for the analysis. It is grouped based on the Zip Code and gives the count of patients hailing from the Zipcode. 

![Summary PDA](/Images/5-PDemo.png)  

### Tables 
   The Patient Demographics Analysis shows the claims table that discusses the individual records of the claims generated for the patients. 

   ![Summary PDA](/Images/7-Claim%20Details%20of%20PDA.png)   

[Top](#sections-of-the-dashboard)