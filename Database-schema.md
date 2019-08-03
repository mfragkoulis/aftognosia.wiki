One of the core capabilities of GSDC that is also explicitly stated in the [use cases](https://github.com/mfragkoulis/gsdc/wiki/Use-cases) is to retrieve a snapshot of the structure and staffing of the public sector at a specific point in time. The database schema incorporates this capability using the *ValidFromTimestamp* and *ValidUntilTimestamp* attributes.

```sql
- Unit (UnitId, UnitDesignation, ValidFromTimestamp, ValidUntilTimestamp)
- UnitStructure (UnitId, SupervisingUnitId, ValidFromTimestamp, ValidUntilTimestamp)
- Employee (EmployeeId, FirstName, LastName, FatherName, MotherName, BirthDate, TaxId, ValidFromTimestamp, ValidUntilTimestamp)
- UnitEmployee (UnitId, EmployeeId, AssignmentId, ValidFromTimestamp, ValidUntilTimestamp)
- Expenses (ExpenseId, OccuredOnDate, InsertedAtTimestamp, UnitId, EmployeeId, Amount)
```