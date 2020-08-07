# Quick start

## Driver init

```python
from hibob import Driver

driver = Driver(
    api_token="YOUR_TOKEN_HERE"
)
```

#### Endpoints usage
Each endpoint is represented with property of [driver](https://github.com/uvoteam/python-hibob/wiki/driver.Driver) instance.

For example [people](https://github.com/uvoteam/python-hibob/wiki/endpoints.People.People) endpoint usage:

```python
people_list = driver.people.list()
```

For more detailed info check other wiki pages - each of them contains detailed description of implemented methods and properties. Reference links are included too.