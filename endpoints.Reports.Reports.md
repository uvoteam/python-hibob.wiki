## Reports methods

#### list

```python
 | list()
```

Returns a list of all company defined reports,
data is filtered based on the access level of the logged-in user.

Only viewable categories are returned.

**References**:

- https://apidocs.hibob.com/reference#get_company-reports

***

#### download\_report

```python
 | download_report(report_id, formatting, include_info=False, locale=None)
```

Download the report by id

Returns report data file of the specified format

**Arguments**:

- `report_id` _float_ - Report id
- `formatting` _str_ - File format
- `include_info` _bool_ - Should include info
- `locale` _str_ - Requested language for the report columns in the format of locale (e.g. fr-FR), if not provided, the user preferences locale is used.
  
**References**:

- https://apidocs.hibob.com/reference#get_company-reports-reportid-download
