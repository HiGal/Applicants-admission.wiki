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