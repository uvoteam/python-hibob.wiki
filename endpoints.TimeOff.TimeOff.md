## TimeOff methods

#### submit\_request

```python
 | submit_request(
       employee_id,
       policy_type,
       start_date,
       end_date,
       description='',
       start_date_portion='all_day',
       end_date_portion='all_day',
       skip_manager_approval=False
   )
```

Submits a new time off request.

**Arguments**:

- `employee_id` _str_ - employee id
- `policy_type` _str_ - Request policy type, e.g. Holiday, Sick or any custom type defined
- `start_date` _date_ - Date of the first day of the time off
- `end_date` _date_ - Date of the last day of the time off
- `description` _str_ - request reason
- `start_date_portion` _str_ - Portion of the first day (all_day, morning, afternoon)
- `end_date_portion` _str_ - Portion of the last day (all_day, morning, afternoon)
- `skip_manager_approval` _bool_ - Admins only can skip the approval policy,
  setting this field to true will create an approved request
  

**References**:

- https://apidocs.hibob.com/reference#post_timeoff-employees-id-requests

***

#### get\_request\_by\_id

```python
 | get_request_by_id(employee_id, request_id)
```

Supplies detailed info about an existing time off request.

**Arguments**:

- `employee_id` _str_ - employee id
- `request_id` _str_ - request id

**References**:

- https://apidocs.hibob.com/reference#get_timeoff-employees-id-requests-requestid

***

#### cancel\_request

```python
 | cancel_request(employee_id, request_id)
```

Cancels an existing time off request.

**Arguments**:

- `employee_id` _str_ - employee id
- `request_id` _str_ - request id
  
**References**:

- https://apidocs.hibob.com/reference#delete_timeoff-employees-id-requests-requestid

***

#### get\_requests\_since\_date

```python
 | get_requests_since_date(since)
```

Returns the list of time off requests approved or canceled since the specified date.

**Arguments**:

- `since` _datetime.datetime_ - Timestamp starting from which to return the changes. Should be in ISO-8601 format, e.g. 2007-04-05T14:30:24.345Z or 2007-04-05T12:30-02:00

**References**:

- https://apidocs.hibob.com/reference#get_timeoff-requests-changes

***

#### who\_is\_out

```python
 | who_is_out(since, until)
```

Returns time off information for a given date range.

**Arguments**:

- `since` _date_ - Start period date
- `until` _date_ - End period date

**References**:

- https://apidocs.hibob.com/reference#get_timeoff-whosout

***

#### who\_is\_out\_today

```python
 | who_is_out_today(today=None)
```

Returns the list of people that have a time off request today or on the specified date.

**Arguments**:

- `today` _date_ - Date to report out of the office. If not specified, the date at UTC at the time of the request is used
  
**References**:

- https://apidocs.hibob.com/reference#get_timeoff-outtoday
