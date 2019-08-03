One of the core capabilities of GSDC that is also explicitly stated in the [use cases](https://github.com/mfragkoulis/gsdc/wiki/Use-cases) is to retrieve a snapshot of the structure and staffing of the public sector at a specific point in time. The database schema incorporates this capability using the *ValidFrom* and *ValidUntil* attributes.

- Unit (UnitId, UnitDesignation, ValidFrom, ValidUntil)
- UnitStructure (UnitId, SupervisingUnitId, ValidFrom, ValidUntil)
- Employee (EmployeeId, FirstName, LastName, FatherName, MotherName, BirthDate, TaxId, ValidFrom, ValidUntil)
- UnitEmployee (UnitId, EmployeeId, AssignmentId, ValidFrom, ValidUntil)
- Expenses (ExpenseId, Timestamp, UnitId, EmployeeId, Amount)