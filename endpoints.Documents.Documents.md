## Documents methods

#### add\_document

```python
 | add_document(employee_id, doc_name, doc_url, tags=None, shared=True)
```

Add a document to an employee to the shared or confidential folder

**Arguments**:

- `employee_id` _str_ - employee id
- `doc_name` _str_ - document name
- `doc_url` _str_ - URL of the document to upload
- `tags` _List[str]_ - document's tags
- `shared` _bool_ - whether document should be uploaded to shared folder or confidential
  

**References**:

- https://apidocs.hibob.com/reference#post_docs-people-id-shared
- https://apidocs.hibob.com/reference#post_docs-people-id-confidential

***

#### delete\_document

```python
 | delete_document(employee_id, doc_id, shared=True)
```

Delete specific document from employee's shared or confidential folder

**Arguments**:

- `employee_id` _str_ - employee id
- `doc_id` _str_ - document id
- `shared` _bool_ - whether document should be deleted from shared folder or confidential
  

**References**:

- https://apidocs.hibob.com/reference#delete_docs-people-id-shared-docid
- https://apidocs.hibob.com/reference#delete_docs-people-id-confidential-docid

***

#### list

```python
 | list(employee_id)
```

Download employee's documents

Returns list of documents and download links.

**Arguments**:

- `employee_id` _str_ - employee id
  

**References**:

- https://apidocs.hibob.com/reference#get_docs-people-id
