## Work methods

#### history

```python
 | history(employee_id)
```

List employee's work history.
Returns a list of work history entries for a given employee

**Arguments**:

- `employee_id` _str_ - employee id
  
**References**:

- https://apidocs.hibob.com/reference#get_people-id-work

***

#### create\_entry

```python
 | create_entry(employee_id, reason, effective_date, title, department, site, site_id, reports_to)
```

Creates a new work entry for a given employee

**Arguments**:

- `employee_id` _str_ - employee id
- `reason` _str_ - reason for this change
- `effective_date` _date_ - the date this entry becomes effective
- `title` _str_ - work title
- `department` _str_ - employee's department
- `site` _str_ - job location
- `site_id` _int_ - job location id
- `reports_to` _str_ - The manager's employee id
  
**References**:

- https://apidocs.hibob.com/reference#post_people-id-work

***

#### delete\_entry

```python
 | delete_entry(employee_id, entry_id)
```

Deletes a work entry from the employees list

**Arguments**:

- `employee_id` _str_ - employee id
- `entry_id` _int_ - the entry id to delete
  
**References**:

- https://apidocs.hibob.com/reference#delete_people-id-work-entry-id

***

#### update\_entry

```python
 | update_entry(employee_id, entry_id, reason, effective_date, title, department, site, site_id, reports_to)
```

Updates a work entry from the employees list

**Arguments**:

- `employee_id` _str_ - employee id
- `entry_id` _int_ - the entry id to update
- `reason` _str_ - reason for this change
- `effective_date` _date_ - the date this entry becomes effective
- `title` _str_ - work title
- `department` _str_ - employee's department
- `site` _str_ - job location
- `site_id` _int_ - job location id
- `reports_to` _str_ - The manager's employee id

**References**:

- https://apidocs.hibob.com/reference#put_people-id-work-entry-id