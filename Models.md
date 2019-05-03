# User

The model defines the User

## `__init__`

Create the new User.

Arguments are not needed for registration.

### Syntax
```python
def __init__(self, username: str = None, password: str = None)
```
### Parameters
`username: str` - Username

`password: str` - Password


## `verify`

Authorize the user.

Credentials should be set before verifying.

### Syntax
```python
def verify(self) -> bool
```

### Return value `bool`
`True` if successfully authorized, `False` otherwise


## `register`

Register the new user.

### Syntax
```python
def register(self, username: str, password: str, name: str, sname: str, email: str, bdate: str)
```

### Parameters
`username: str` - Username

`password: str` - Password

`name: str` - Name (first name)

`sname: str` - Surname (last name)

`email: str` - Email

`bdate: str` - Birth date in format `yyyy-mm-dd`