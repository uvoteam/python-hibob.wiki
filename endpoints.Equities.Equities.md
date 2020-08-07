## Equities methods

#### list

```python
 | list(employee_id)
```

Returns a list of equity grants for a given employee.

**Arguments**:

- `employee_id` _str_ - employee id

**References**:

- https://apidocs.hibob.com/reference#get_people-id-equities

***

#### create\_entry

```python
 | create_entry(
       employee_id, 
       reason,
       effective_date,
       quantity,
       equity_type,
       vesting_commencement_date,
       consent_number,
       grant_date,
       exercise_price_value,
       exercise_price_currency,
       vesting_term,
       grant_type,
       option_expiration=None
   )
```

Creates a new equity grant for a given employee

**Arguments**:

- `employee_id` _str_ - employee id
- `reason` _str_ - reason for this change
- `effective_date` _date_ - the date this entry becomes effective
- `quantity` _float_ - number of equities granted
- `equity_type` _str_ - The type of the grant
- `vesting_commencement_date` _date_ - Vesting commencement date
- `consent_number` _str_ - Consent number
- `grant_date` _date_ - Date the equity was granted
- `exercise_price_value` _float_
- `exercise_price_currency` _str_ - 3 letter currency code
- `vesting_term` _str_ - Terms for exercising this grant
- `grant_type` _str_ - Grant type. One of: 
    - `Initial Grant`
    - `Merit Grant`
- `option_expiration` _date_ - Date the options expire
  
**References**:

- https://apidocs.hibob.com/reference#post_people-id-equities

***

#### delete\_entry

```python
 | delete_entry(employee_id, entry_id)
```

Deletes an equity grant for an employee

**Arguments**:

- `employee_id` _str_ - employee id
- `entry_id` _int_ - the entry id to delete

**References**:

- https://apidocs.hibob.com/reference#delete_people-id-equities-entry-id