## Salaries methods

#### history

```python
 | history(employee_id)
```

List employee's salary history

Returns a list of salary history entries for a given employee.

**Arguments**:

- `employee_id` _str_ - employee id
  
**References**:

- https://apidocs.hibob.com/reference#get_people-id-salaries

***

#### create\_entry

```python
 | create_entry(employee_id, reason, effective_date, base_value, base_currency, pay_period, pay_frequency)
```

Creates a new salary entry for a given employee

**Arguments**:

- `employee_id` _str_ - employee id
- `reason` _str_ - reason for this change
- `effective_date` _date_ - the date this entry becomes effective
  base_value (float):
- `base_currency` _str_ - 3 letter currency code
- `pay_period` _str_ - represents the period for this salary entry.
  One of: 
    - `Annual`
    - `Hourly`
    - `Daily`
    - `Weekly`
    - `Monthly`
- `pay_frequency` _str_ - represents the frequency the salary is paid.
  One of: 
    - `Weekly`
    - `Monthly`
    - `Pro rata`
    - `Every two weeks`
    - `Twice a month`
    - `Four weekly`

**References**:

- https://apidocs.hibob.com/reference#post_people-id-salaries

***

#### delete\_entry

```python
 | delete_entry(employee_id, entry_id)
```

Deletes a salary entry from the employees list

**Arguments**:

- `employee_id` _str_ - employee id
- `entry_id` _int_ - the entry id to delete

**References**:

- https://apidocs.hibob.com/reference#delete_people-id-salaries-entry-id
