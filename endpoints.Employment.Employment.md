## Employment methods

#### history

```python
 | history(employee_id)
```

List employee's employment history

Returns a list of employment history entries for a given employee.

**Arguments**:

- `employee_id` _str_ - employee id
  
**References**:

- https://apidocs.hibob.com/reference#get_people-id-employment

***

#### create\_entry

```python
 | create_entry(employee_id, reason, effective_date, contract, entry_type, salary_pay_type)
```

Creates a new employment entry for a given employee

**Arguments**:

- `employee_id` _str_ - employee id
- `reason` _str_ - reason for this change
- `effective_date` _date_ - the date this entry becomes effective
- `contract` _str_ -
- `entry_type` _str_ -
- `salary_pay_type` _str_ -
  
**References**:

- https://apidocs.hibob.com/reference#post_people-id-employment

***

#### delete\_entry

```python
 | delete_entry(employee_id, entry_id)
```

Deletes a employment entry from the employees list

**Arguments**:

- `employee_id` _str_ - employee id
- `entry_id` _int_ - the entry id to delete
  
**References**:

- https://apidocs.hibob.com/reference#delete_people-id-employment-entry-id

***

#### update\_entry

```python
 | update_entry(employee_id, entry_id, reason, effective_date, contract, entry_type, salary_pay_type)
```

Updates a employment entry from the employees list

**Arguments**:

- `employee_id` _str_ - employee id
- `entry_id` _int_ - the entry id to update
- `reason` _str_ - reason for this change
- `effective_date` _date_ - the date this entry becomes effective
- `contract` _str_ - 
- `entry_type` _str_ -
- `salary_pay_type` _str_ -
  
**References**:

- https://apidocs.hibob.com/reference#put_people-id-employment-entry-id