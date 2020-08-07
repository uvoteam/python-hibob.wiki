## People properties

#### employment

```python
 | @property
 | employment()
```

**Returns**:

  Instance of [`endpoints.Employment.Employment`](https://github.com/uvoteam/python-hibob/wiki/endpoints.Employment.Employment)

***

#### work

```python
 | @property
 | work()
```

**Returns**:

  Instance of [`endpoints.Work.Work`](https://github.com/uvoteam/python-hibob/wiki/endpoints.Work.Work)

***

#### salaries

```python
 | @property
 | salaries()
```

**Returns**:

  Instance of [`endpoints.Salaries.Salaries`](https://github.com/uvoteam/python-hibob/wiki/endpoints.Salaries.Salaries)

***

#### variable_payments

```python
 | @property
 | variable_payments()
```

**Returns**:

  Instance of [`endpoints.VariablePayments.VariablePayments`](https://github.com/uvoteam/python-hibob/wiki/endpoints.VariablePayments.VariablePayments)

***

#### training

```python
 | @property
 | training()
```

**Returns**:

  Instance of [`endpoints.Training.Training`](https://github.com/uvoteam/python-hibob/wiki/endpoints.Training.Training)

***

#### equities

```python
 | @property
 | equities()
```

**Returns**:

  Instance of [`endpoints.Equities.Equities`](https://github.com/uvoteam/python-hibob/wiki/endpoints.Equities.Equities)

***

## People methods

#### list

```python
 | list(show_inactive=False)
```

Read company people

List of all active people of the company,
data is filtered based on the access level of the logged-in user.

Only viewable categories are returned.

**Arguments**:

- `show_inactive` _bool_ - should include inactive employees
  

**References**:

- https://apidocs.hibob.com/reference#get_people

***

#### search\_employee

```python
 | search_employee(identifier)
```

Read company people by id or email

Returns the employee by the specified id or email.

**Arguments**:

- `identifier` _str_ - employee id or email
  

**References**:

- https://apidocs.hibob.com/reference#get_people-identifier

***

#### uninvite

```python
 | uninvite(employee_id)
```

Revoke access to bob for employee

**Arguments**:

- `employee_id` _str_ - employee id
  

**References**:

- https://apidocs.hibob.com/reference#post_employees-identifier-uninvite

***

#### invite

```python
 | invite(employee_id, wizard_id)
```

Invite an employee with a welcome wizard Id.

**Arguments**:

- `employee_id` _str_ - employee id
- `wizard_id` _int_ - 
  

**References**:

- https://apidocs.hibob.com/reference#post_employees-employeeid-invitations

***

#### start\_date

```python
 | start_date(employee_id, start_date, reason=None)
```

Set or update employee's start-date.

**Arguments**:

- `employee_id` _str_ - employee id
- `start_date` _date_ - the date this entry becomes effective
- `reason` _str_ - additional info for the start date update
  

**References**:

- https://apidocs.hibob.com/reference#post_employees-employeeid-start-date

***

#### profiles

```python
 | profiles(sort_by="firstName")
```

Read public profile section of an employee
Returns the public section of all the active employees of the logged-in user company

**Arguments**:

- `sort_by` _str_ - optional field name to sort by, defaults to firstName
  

**References**:

- https://apidocs.hibob.com/reference#get_profiles

***

#### read\_avatar

```python
 | read_avatar(email)
```

Read avatar for an employee

**Arguments**:

- `email` _str_ - employee email
  

**References**:

- https://apidocs.hibob.com/reference#get_avatars

***

#### read\_avatar\_by\_id

```python
 | read_avatar_by_id(employee_id)
```

Read avatar for an employee id

**Arguments**:

- `employee_id` _str_ - employee id
  

**References**:

- https://apidocs.hibob.com/reference#get_avatars-employeeid

***

#### upload\_avatar\_by\_id

```python
 | upload_avatar_by_id(employee_id, url)
```

Upload employee's avatar by providing a URL to the image to upload.

**Arguments**:

- `employee_id` _str_ - employee id
- `url` _str_ - the image to upload.
  

**References**:

- https://apidocs.hibob.com/reference#put_avatars-employeeid

***

#### my\_avatar

```python
 | my_avatar()
```

Read logged-in user avatar

**References**:

- https://apidocs.hibob.com/reference#get_my-avatar

***

#### update\_email

```python
 | update_email(employee_id, email)
```

Change an employee's email.
Can't change self email, an invitation will be sent to the new address
to verify the email if the employee is invited/active

**Arguments**:

- `employee_id` _str_ - employee id
- `email` _str_ - new employee's email
  

**References**:

- https://apidocs.hibob.com/reference#put_people-id-email

***

#### lifecycle

```python
 | lifecycle(employee_id)
```

List employee's life-cycle status history
Returns a list of life-cycle history entries for a given employee.

**Arguments**:

- `employee_id` _str_ - employee id
  

**References**:

- https://apidocs.hibob.com/reference#get_people-id-lifecycle