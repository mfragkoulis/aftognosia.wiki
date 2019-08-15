The Aftognosia system's data will be managed by a relational database management system.
Each relational table's primary key is displayed in bold font.

One of the core capabilities of Aftognosia that is also explicitly stated in the [use cases](https://github.com/mfragkoulis/aftognosia/wiki/Use-cases) is to retrieve a snapshot of the structure and staffing of the public sector at a specific point in time. The database schema incorporates this capability using the *ValidFromTimestamp (VFT)* and *ValidUntilTimestamp (VUT)* attributes.

<code>*Unit* (**UnitId**, UnitDesignation, VFT, **VUT**)</code>

<code>*UnitStructure* (**UnitId**, SupervisingUnitId, VFT, **VUT**)</code>

<code>*Employee* (**EmployeeId**, FirstName, LastName, FatherName, MotherName, BirthDate, TaxId, VFT, **VUT**)</code>

<code>*UnitEmployee* (**UnitId**, **EmployeeId**, AssignmentId, VFT, **VUT**)</code>

<code>*Expense* (**ExpenseId**, OccuredOnDate, InsertedAtTimestamp, UnitId, EmployeeId, ExpenseDesignation, Amount)</code>