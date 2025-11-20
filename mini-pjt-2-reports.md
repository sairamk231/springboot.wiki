In this project, we will implement
1. How to implement dynamic search in project
2. How to generate excel report with search criteria
3. How to generate pdf report with search criteria

DB Tables::

Eligible_id    int   pk
name           char
mobile_no      char
email          char
gender         char
ssn            int
plan_name       char
plan_status     char
plan_start_date date
plan_end_date   date
created_on      date
updated_on       date
created_by        char
updated_by       char


classes

elgibilityDtls.java (entity class)

elgibilityDtlsRepo.java (repo interface)

ReportsService.java   (service interface)

ReportsServiceImpl.java (service interface implementatin)

ReportsRestController.java  (class)

AppProperties.java

AppConstants.java