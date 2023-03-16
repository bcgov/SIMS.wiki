## What it is

Complete history of money amounts that the student own(or owned) one day alongside with what was paid back by the same student.

## Which types of records are kept

1. Total balance imported from SFAS (only CSLF, BCSL)
   - When the student creates his account
   - When the student already has an account and SFAS tells SIMS that there was a change
2. Manual entries added by the Ministry
   - Allow to add deductions once the student paid his debt
   - Allow fix an wrong entered value
3. Overawards generated during reassessments where the student already received more money then it was entitled to.

## Sample Deduction Scenario (overawards deductions during e-Cert generation)

### Assuming a student with the below balance history already in place.

| Type                   | $ amount | Loan |                                     |
| ---------------------- | -------: | ---- | ----------------------------------- |
| Legacy overaward       |      500 | CSLF | _Imported from SFAS_                |
| Reassessment overaward |     1750 | BCSL | _Generated during a reassessment_   |
| Reassessment overaward |      800 | CSLF | _Generated during a reassessment_   |
| Manual record          |     -500 | CSLF | _Added by a Ministry user manually_ |

Current total balance per loan

- **CSLF**: $800
- **BCSL**: $1750

### Assuming the below disbursements for an application **ABC** waiting to b disbursed.

| Application ABC | Loan | $ Amount | e-Cert  |
| --------------- | ---- | -------: | ------- |
| Disbursement 1  | CSLF |     2000 | Pending |
|                 | BCSL |     1000 | Pending |
| Disbursement 2  | CSLF |     2000 | Pending |
|                 | BCSL |     1000 | Pending |

### Assuming the below disbursements for an application **ABC** when the **first disbursement** was already sent.

| Application ABC | Loan | $ Amount | Overaward deducted | e-Cert  | e-Cert Amount |
| --------------- | ---- | -------: | -----------------: | ------- | ------------: |
| Disbursement 1  | CSLF |     2000 |                800 | Sent    |          1200 |
|                 | BCSL |     1000 |               1000 | Sent    |             0 |
| Disbursement 2  | CSLF |     2000 |                    | Pending |               |
|                 | BCSL |     1000 |                    | Pending |               |

### How the student overaward balance is impacted.

| Type                   | $ amount | Loan | Application                          |
| ---------------------- | -------: | ---- | ------------------------------------ |
| Legacy overaward       |      500 | CSLF |                                      |
| Reassessment overaward |     2000 | BCSL | Some past application prior to ABC   |
| Reassessment overaward |      500 | CSLF | Some past application prior to ABC   |
| Manual record          |     -500 | CSLF |                                      |
| Award deducted         |     -800 | CSLF | Application ABC - First disbursement |
| Award deducted         |    -1000 | BCSL | Application ABC - First disbursement |

Updated student balance after **first disbursement**.

- **CSLF**: $0
- **BCSL**: $750

### Assuming the below disbursements for an application **ABC** when the **second disbursement** was already sent.

| Application ABC | Loan | $ Amount | Overaward deducted | e-Cert | e-Cert Amount |
| --------------- | ---- | -------: | -----------------: | ------ | ------------: |
| Disbursement 1  | CSLF |     2000 |                800 | Sent   |          1200 |
|                 | BCSL |     1000 |               1000 | Sent   |             0 |
| Disbursement 2  | CSLF |     2000 |                  0 | Sent   |          2000 |
|                 | BCSL |     1000 |                750 | Sent   |           350 |

### How the student overaward balance is impacted.

| Type                   | $ amount | Loan | Application                           |
| ---------------------- | -------: | ---- | ------------------------------------- |
| Legacy overaward       |      500 | CSLF |                                       |
| Reassessment overaward |     2000 | BCSL | Some past application prior to ABC    |
| Reassessment overaward |      500 | CSLF | Some past application prior to ABC    |
| Manual record          |     -500 | CSLF |                                       |
| Award deducted         |     -500 | CSLF | Application ABC - First disbursement  |
| Award deducted         |    -1000 | BCSL | Application ABC - First disbursement  |
| Award deducted         |     -750 | BCSL | Application ABC - Second disbursement |

Updated student balance after **second disbursement**.

- **CSLF**: $0
- **BCSL**: $0
