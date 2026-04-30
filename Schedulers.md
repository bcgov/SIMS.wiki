# 1. Descriptions
### 1.1 archive-applications 
Archive applications some days after offering is completed.
### 1.2 atbc-response-integration **NOT IN USE** 
Checks for ATBC processed records. 
### 1.3. cra-process-integration
Income verification request creation.
### 1.4. cra-response-integration 
Income verification response.
### 1.5. disbursement-receipts-file-integration 
Imports the disbursement receipt.
### 1.6. ece-process-integration 
Generates ECE (CON) file for institutions that have integration.
### 1.7. ece-process-response-integration 
Read the ECE Response file (CONR) from institutions to update COE and sends email to the integration_contact.
### 1.8. federal-restrictions-integration 
Import federal restrictions snapshot, creates new federal restrictions for any SIMS students and resolves any active federal restrictions when they do not exist on the inbound file.
### 1.9. full-time-e-cert-integration 
Generates full-time e-Certs.
### 1.10. full-time-feedback-integration 
Imports e-Cert full-time feedback file with errors.
### 1.11. full-time-msfaa-integration 
Creates the full-time MSFAA pending records file request.
### 1.12. full-time-msfaa-process-response-integration
Imports the full-time MSFAA confirmation/cancellation.
### 1.13. full-time-msfaa-process-response-integration
Imports the full-time MSFAA confirmation/cancellation. 
### 1.14. ier12-integration
Creates the Institution IER12 file.
### 1.15. part-time-e-cert-integration
Generates part-time e-Certs.
### 1.16. part-time-feedback-integration
Imports e-Cert part-time feedback file with errors.
### 1.17. part-time-msfaa-process-integration
Creates the part-time MSFAA pending records file request. 
### 1.18. part-time-msfaa-process-response-integration
Imports the part-time MSFAA confirmation/cancellation.
### 1.19. sfas-integration
Imports SFAS individuals, applications, restrictions.
### 1.20. sin-validation-process-integration
SIN validation request. 
### 1.21. sin-validation-response-integration
SIN validation response. 
### 1.22. student-loan-balances-part-time-integration
Import part-time student loan balances. 
### 1.23. cas-supplier-integration
CAS supplier integration. 
### 1.24. cas-invoices-batches-creation
CAS Invoices Batches Creation. 
### 1.25. cas-send-invoices
CAS Send Invoices. 
### 1.26. application-changes-report-integration
Application changes report integration. 
### 1.27. student-application-notifications
Email notification - PD/PPD Student reminder email 8 weeks before end date. 
### 1.28. e-cert-cancellation-response-integration 
Process the e-cert cancellation file(s) and reject the disbursements. 
### 1.29. t4a-upload-enqueuer
Search T4A files in SFTP and create t4a-upload queue batches. 




# Job Details

| Scheduler Name                                         | Cron expression             | UTC            | PST      | REPEAT                                                  | SEQUENTIAL  | ARCHIVING ON ERROR |
| ------------------------------------------------------ | ------------------------    | ---------------| -------- | ------------------------------------------------------- |------------ | -------------------|
| archive-applications                                   | 0 7 \* \* \*                | 7:00 AM        | 11:00 PM | Every day.                                              | -           | -                  |
| atbc-response-integration                              | 0 17 \* \* \*               | 5:00 PM        | 9:00 AM  | Every day.                                              | -           | -                  |
| cra-process-integration                                | 0 5 \* \* \*                | 5:00 AM        | 9:00 PM  | Every day.                                              | -           | -                  |
| cra-response-integration                               | 0 16 \* \* \*               | 4:00 PM        | 8:00 AM  | Every day.                                              | NO          | YES                |
| disbursement-receipts-file-integration                 | 0 14 \* \* 1-5               | 2:00 PM        | 6:00 AM  | Weekdays.                                               | NO          | YES                |
| ece-process-integration                                | 0 6 \* \* \*                | 6:00 AM        | 10:00 PM | Every day.                                              | -           | -                  |
| ece-process-response-integration                       | 0 14 \* \* \*               | 2:00 PM        | 9:00 PM  | Every day.                                              | NO          | YES                |
| federal-restrictions-integration                       | 0 13 \* \* \*               | 1:00 PM        | 5:00 AM  | Every day.                                              | NO          | YES                |
| full-time-e-cert-integration                           | 0 6 \* \* \*                | 6:00 AM        | 10:00 PM | Every day.                                              | -           | -                  |
| full-time-feedback-integration                         | 0 20 \* \* \*               | 8:00 PM        | 12:00 PM | Every day.                                              | NO          | NO                 |
| full-time-msfaa-integration                            | 0 9 \* \* \*                | 9:00 AM        | 1:00 AM  | Every day.                                              | -           | -                  |
| full-time-msfaa-process-response-integration           | 15 17 \* \* \*              | 5:15 PM        | 9:15 AM  | Every day.                                              | NO          | YES                |
| ier12-integration                                      | 15/30 \* \* \* \*           | -              | -        | Every 30 minutes at :15 and :45 minutes on the hour     | -           | -                  |
| part-time-e-cert-integration                           | 0 8 \* \* \*                | 8:00 AM        | 12:00 AM | Every day.                                              | -           | -                  |
| part-time-feedback-integration                         | 0 12 \* \* \*               | 12:00 PM       | 4:00 AM  | Every day.                                              | NO          | NO                 |
| part-time-msfaa-process-integration                    | 0 8 \* \* \*                | 8:00 AM        | 12:00 AM | Every day.                                              | -           | -                  |
| part-time-msfaa-process-response-integration           | 0 12 \* \* \*               | 12:00 PM       | 4:00 AM  | Every day.                                              | NO          | YES                |
| sfas-integration                                       | 15/30 \* \* \* \*           | -              | -        | Every 30 minutes at :15 and :45 minutes on the hour     | YES         | NO                 |
| sin-validation-process-integration                     | 0 14 \* \* \*               | 2:00 PM        | 6:00 AM  | Every day.                                              | -           | -                  |
| sin-validation-response-integration                    | 0 14 \* \* \*               | 2:00 PM        | 6:00 AM  | Every day.                                              | NO          | YES                |
| student-loan-balances-part-time-integration            | 30 6 \* \* \*               | 6:30 AM        | 22:30 PM | Every day.                                              | NO          | YES                |
| cas-supplier-integration                               | 0 20 \* \* 1-5              | 8:00 PM        | 12:00 PM | Weekdays.                                               | -           | -                  |
| cas-invoices-batches-creation                          | 0 4 * * 1-5                 | 4:00 AM        | 8:00 PM  | Weekdays.                                               | -           | -                  |
| cas-send-invoices                                      | 0 2,15,20 \* \* 1-5                 | 2:00 AM, 3:00 PM, 8:00 PM | 6:00 PM, 7:00 AM, 12:00 PM | Weekdays.                                               | -           | -                  |
| application-changes-report-integration                 | 0 16 \* \* 1                | 4:00 PM        | 8:00 AM  | Every week on Monday.                                   | -           | -                  |
| student-application-notifications                      | 0 8 \* \* \*   | 8:00 AM  | 12:00 PM  | Every day.                                  | -           | -                  |
| e-cert-cancellation-response-integration               | 0 4 \* \* 7    | 4:00 AM  | 8:00 PM   | Every week on Sunday(PST Saturday).         | NO          | NO                 |
| t4a-upload-enqueuer                                    | 0 13 \* 2-5 \*             | 1:00 PM        | 5:00 AM   | Every day, from February to May.         | NO          | YES                 |