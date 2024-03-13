## What is it?

Every year there is a need to enable Student Applications to be submitted to a new Ministry Program Year (August 1st, 2021 till July 31st, 2022).
Below is the sequence of steps required to create the baseline for a new program year based on the previous program year.
The example below will assume that the current program year is 2023-2024 and the new 2024-2025 will be enabled.

### Duplicate BPMN files from the previous year and adjust them
1. Copy `fulltime-assessment-2023-2024.bpmn` and rename it as `fulltime-assessment-2024-2025.bpmn`.
2. Copy `parttime-assessment-2023-2024.bpmn` and rename it as `parttime-assessment-2024-2025.bpmn`.
3. Ensure to update the internal variable names previously referencing the source year (`name`, `processRef`, and `id`) on the above BPMNs. Please see the example below.
![image](https://github.com/bcgov/SIMS/assets/61259237/15759e57-5bfa-46bf-8fcc-61f34f2d6ab2)

## Reference tickets

- [#2705 - Program Year 24/25 Updates](https://app.zenhub.com/workspaces/student-information-management-system-5fce9df5aa1b45000e937014/issues/gh/bcgov/sims/2705)
