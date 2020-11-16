# Users

## Schema definition

```
{
  _id: String,
  name: String,
  email: String,
  password: String,
  tokens: Array
}
```

_id: It is the unique identifier of the object
name: It is the name of the user
email: It is the email of the user, it is used to log in the system
password: It is a secret text string used by the user to login, it must be at least 5 character long
tokens: It is an array of token used to save the user login sessions
