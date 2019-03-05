# Reports

- [Work Completion Status - Silt Removal](https://github.com/OpenCHS/ddm/wiki/Home/#work-completion-status---silt-removal)

## Work Completion Status - Silt Removal

### Criteria / Logic for data

Data will be calculated for waterbody type ‘DAM’ in each district and the data will be from ‘Registration’, enrolment, ‘Record JCB details’, ‘Record Poclain details’, baseline survey and end-line survey.

### Columns (along with logic for columns except the basic ones):

|Column|Info|
|:--------|-----|
|District | Name of District|
|NGO | Name of NGOs related to that district|
|Estimated Amount of Silt|SUM of field `Amount of silt` (from the enrolment form) GROUP BY District|
|Silt Excavated|SUM of the column “Quantity of silt removed” (from Record JBC details and ‘Record Poclain details’ from) GROUP BY District|
|Percentage of Silt excavated|((Silt Excavated/ Estimated Amount of Silt) *100) GROUP BY District.|
|No of structures as per plan|Total No of water body in each district from registration form.|
|No of structures Completed|No of structures for which end-line survey is complete in each district| 
|No of Structure In Progress|No of structures for which base-line survey is complete but end line survey is not completed in each district|
|No of structure pending|No of structures for which base-line survey is not completed in each district|
|Remarks|empty space|

### Filters

Date range filter. (date range will be based on the column for eg. for ‘No of structure completed/In progress/Pending’ it will be calculated on the date of baseline and end line survey. For the column ‘Silt excavated’, it will be calculated on the date of for ‘record desilting data’ form etc.)
