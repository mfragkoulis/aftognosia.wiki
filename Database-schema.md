One of the core capabilities of GSDC that is also explicitly stated in the [use cases](https://github.com/mfragkoulis/gsdc/wiki/Use-cases) is to retrieve a snapshot of the structure and staffing of the public sector at a specific point in time. The database schema incorporates this capability using the *ValidFromTimestamp (VFT)* and *ValidUntilTimestamp (VUT)* attributes.

```sql
- Unit (UnitId, UnitDesignation, VFT, VUT)
- UnitStructure (UnitId, SupervisingUnitId, VFT, VUT)
- Employee (EmployeeId, FirstName, LastName, FatherName, MotherName, BirthDate, TaxId, VFT, VUT)
- UnitEmployee (UnitId, EmployeeId, AssignmentId, ValidFromTimestamp, VUT)
- Expenses (ExpenseId, OccuredOnDate, InsertedAtTimestamp, UnitId, EmployeeId, ExpenseDesignation, Amount)
```