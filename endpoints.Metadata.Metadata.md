## Metadata methods

#### company\_lists

```python
 | company_lists()
```

Get all company lists

**References**:

- https://apidocs.hibob.com/reference#get_company-named-lists

***

#### company\_list\_by\_name

```python
 | company_list_by_name(list_name)
```

Get a specific company list by name

**Arguments**:

- `list_name` _str_ - internal name of the list
  

**References**:

- https://apidocs.hibob.com/reference#get_company-named-lists-listname

***

#### add\_item\_to\_list

```python
 | add_item_to_list(list_name, name)
```

Add a new item to an existing list

**Arguments**:

- `list_name` _str_: internal name of the list
- `name` _str_ - Name of the item
  

**References**:

- https://apidocs.hibob.com/reference#post_company-named-lists-listname