As program years become obsolete, they can be removed from the system.

### Deactivate the program year in the database
Create a database migration to set the obsolete program year's is_active entry to false in the `sims.program_years` table.

### Remove the program year bpmn files
Remove the assessment bpmn files for the obsolete program year. (For example, fulltime-assessment-2022-2023.bpmn and parttime-assessment-2023-2023.bpm for the program year 2023-2023.)

### Remove related program year logic from dmn files
Search the .dmn files for the program year that is being removed. (For example, fulltime-assessment-decisions.dmn.) Remove all rules referring to the removed program year.

### Remove the program year forms
Remove the program year specific forms for the obsolete program year which includes but it not necessarily limited to sfaa and supportingusersparent.
(For example, sfaa2022-23.json and supportingusersparent2022-2023.json for the program year 2022-2023.)

###
TODO Dynamic Form Config?

### Remove related E2E tests
If there are still end to end tests specifically for the program year that is now obsolete, also remove those.