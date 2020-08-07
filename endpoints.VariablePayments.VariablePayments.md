## VariablePayments methods

#### list

```python
 | list(employee_id)
```

List employee's variable payments
Returns a list of variable payments for a given employee.

**Arguments**:

- `employee_id` _str_ - employee id
  
**References**:

- https://apidocs.hibob.com/reference#get_people-id-variable

***

#### create\_entry

```python
 | create_entry(employee_id, reason, effective_date, amount_value, amount_currency, pay_type, payment_period)
```

Creates a new variable payment for a given employee

**Arguments**:

- `employee_id` _str_ - employee id
- `reason` _str_ - reason for this change
- `effective_date` _date_ - the date this entry becomes effective
- `amount_value` _float_ -
- `amount_currency` _str_ - 3 letter currency code
- `pay_type` _str_ - The type of the variable pay
- `payment_period` _str_ - represents the period for this variable entry.
  One of: 
    - `Annual`
    - `Half-Yearly`
    - `Quarterly`
    - `Monthly`
  
**References**:

- https://apidocs.hibob.com/reference#post_people-id-variable

***

#### delete\_entry

```python
 | delete_entry(employee_id, entry_id)
```

Deletes a variable payment for an employee

**Arguments**:

- `employee_id` _str_ - employee id
- `entry_id` _int_ - the entry id to delete
  
**References**:

- https://apidocs.hibob.com/reference#delete_people-id-variable-entry-id
