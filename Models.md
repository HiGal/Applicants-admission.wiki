# Models

## User
```python
User(self, username: str = None, password: str = None)
```

Model defines the User.

### verify
```python
User.verify(self) -> bool
```

Authorize the user.

Credentials should be set before verifying.

:return: True if successfully authorized, False otherwise

### register
```python
User.register(self, username: str, password: str, name: str, sname: str, email: str, bdate: str)
```

Register the new user.

:param username: Username
:param password: Password
:param name: Name (first name)
:param sname: Surname (last name)
:param email: Email
:param bdate: Birth date in format yyyy-mm-dd

### contacts
```python
User.contacts(self) -> Union[Dict[str, str], NoneType]
```

Retrieve the user contacts.

:return: Dictionary in format `{ index: str, region: str,
city: str, street: str, building: str, corpus: str, flat: str }`

### update_contacts
```python
User.update_contacts(self, index: str, region: str, city: str, street: str, building: str, corpus: str, flat: str)
```

Update user contacts.

:param index: Index
:param region: Region
:param city: City
:param street: Street
:param building: Building
:param corpus: Corpus
:param flat: Flat

### get_info
```python
User.get_info(self) -> Dict[str, str]
```

Get main user information.

MAKE SURE YOU HAVE TURNED OFF THE TESTING FLAG!

:return: Dictionary in in format `{ name: str, surname: str, email: str, birthday: str, gender: str, citizen: str }`

### update_info
```python
User.update_info(self, fname: str, sname: str, bdate: str, gender: str, citizenship: str)
```

Update main user info.

:param fname: First name
:param sname: Surname (last name)
:param bdate: Birth date in format `yyyy-mm-dd`
:param gender: Gender (M / F / ND)
:param citizenship: Citizenship country

### add_photo
```python
User.add_photo(self, photo_extension: str, photo_binary_data: int, byte_count: int, username: str)
```

Insert user profile photo into database.

Decode as integer and send to server and then decode it to binary form.

:param photo_extension: Photo file extension
:param photo_binary_data: Photo data
:param byte_count: Number of bytes in photo data
:param username: User username

### get_photo
```python
User.get_photo(self, username: str) -> Union[Dict[str, int], NoneType]
```

Retrieve the user profile photo from database.

:param username: Username
:return: Dictionary in format `{ photo_integer, byte_count }`

## PassportData
```python
PassportData(self, username, passport_series=None, passport_number=None, issue_date=None, issuing_authority=None)
```

Model defines the passport data.

### Optional
```python
PassportData._SpecialForm.__call__(*args, **kwds)
```

### register
```python
PassportData.register(self, passport_series: str, passport_num: str, issue_date: str, issuing_authority: str) -> bool
```

Register new passport data.

Uses the user password to encrypt the data.

:param passport_series: Passport series
:param passport_num: Passport number
:param issue_date: Document issue date
:param issuing_authority: Document issuing authority
:return: False if user not found, True on success

### retrieve
```python
PassportData.retrieve(self) -> bool
```

Load passport data into this object.

:return: False if user not found, True on success

### get_data_without_db
```python
PassportData.get_data_without_db(self) -> Dict[str, str]
```

Get passport data as dictionary.

Available keys: passport_series, passport_number, issue_date, issuing_authority

:return: Dictionary with data

## Portfolio
```python
Portfolio(self, username: str)
```

Model defines the Portfolio.

### insert_file
```python
Portfolio.insert_file(self, document)
```

Insert user portfolio into database.

:param document: Portfolio data
:return: Just True

### retrieve
```python
Portfolio.retrieve(self) -> Union[Dict[str, int], NoneType]
```

Retrieve the portfolio.

:return: Dictionary with { attachment_integer: str, byte_count: int }