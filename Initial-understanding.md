# Top level summary

Create maintainable code to extract RRED data from REDCap on the DSH. This should have quality checks and export anonymised data for reporting. Populate word document template tables with the reporting data and automate emailing reports. 

## [Reading Recovery Evaluation Database (RRED)](https://www.ucl.ac.uk/reading-recovery-europe/reading-recovery-network/reading-recovery-evaluation-database) background

- Reading Recovery (RR) is an intervention to designed to support struggling readers. RRED is used to collect pupil progress longitudinally from ~600 teachers and ~3000 pupils in the programme. 
- Teachers use REDCap survey to enter their pupil's data, this is hosted on UCL's Data Safe Haven (DSH).
- An export of two successive years is required to make sure you catch all pupils who have been involved in the intervention.
- Reports are generated at different levels:
  - School
  - Centre (national groupings of schools)
  - National (only for ireland or malta)
  - Implementation (entire european study)

Annual Timeline for RR

- Study close is in June/July (teachers may enter all their data at this point in time)
- Reporting in September/October

## Initial ask

Areas of work:

- Extract and process data 
    - Improvements to data export process
    - Add unit tests for key methods and set up continuous integration testing and linting (making sure every changes passes tests and coding styles)
- Data quality checks
    - Ensure from previous reports that we can catch errors in data
    - Output report of data errors found
    - Trial run of reports (one at each level) with UAT
- Report generation
    - Population of tables only from template word files by iteration
    - Sumarising and reporting any unresolvable errors
- Automated sending of reports
    - After sign off of reports, automated sending of these reports to email addresses tied to each account

What the current work doesn't cover:

- redcap form (nice to have, not included in costings)
    - Rationalise field names
    - Add verification and validation of fields to reduce input errors
- automated check for misfilled data while the study is running
- method for school leads to be able to check the state of their teacher's progress on submitting surveys
