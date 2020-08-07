## Training methods

#### list

```python
 | list(employee_id)
```

List employee's training records

**Arguments**:

- `employee_id` _str_ - employee id
  
**References**:

- https://apidocs.hibob.com/reference#get_people-id-training

***

#### create\_entry

```python
 | create_entry(employee_id, reason, effective_date, name, description, cost_value, cost_currency, status, frequency, start_date, end_date, document_id)
```

Creates a new training records for a given employee

**Arguments**:

- `employee_id` _str_ - employee id
- `reason` _str_ - reason for this change
- `effective_date` _date_ - the date this entry becomes effective
- `name` _str_ - Name of the training entry. The name must be of an item in the training list field
- `description` _str_ - Further description about the training entry
- `cost_value` _float_ -
- `cost_currency` _str_ - 3 letter currency code
- `status` _str_ - Status of the training entry
- `frequency` _str_ - Frequency of the training entry. The name must be of an item in the frequency list field
- `start_date` _date_ - the date this entry becomes effective
- `end_date` _date_ - date of training completion
- `document_id` _float_ - Document id of the document attached to this training entry
  
**References**:

- https://apidocs.hibob.com/reference#post_people-id-training

***

#### delete\_entry

```python
 | delete_entry(employee_id, entry_id)
```

Deletes a training record for an employee

**Arguments**:

- `employee_id` _str_ - employee id
- `entry_id` _int_ - the entry id to delete
  
**References**:

- https://apidocs.hibob.com/reference#delete_people-id-training-entry-id