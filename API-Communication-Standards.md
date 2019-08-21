## Data Format: JSON

All requests will send/receive JSON to pass data. 

### Authenticating Requests: HTTP Header for `email_id` and `otp`

HTTP Headers should be used for requesting OTP value and/or authenticating future requests. The combination of `email_id` and `otp` will authenticate the user in these requests.

It is recommended the `email_id` be returned in the response header (or in the response JSON object) to allow the requestor to confirm the response matches:

#### Example HTTP Headers

```
Content-Type: application/form-data
email_id: andy@sizeable.is
otp: 12345
```

```
Content-Type: application/json
email_id: andy@sizeable.is
otp: 12345
```

### Property Names

As a standard, let's use lower-case characters and underscores that are descriptive of what the content is:

```json
{
    "first_name" : "Andy",
    "last_name" : "Stratton",
    "email" : "andy@sizeable.is",
    "phone_mobile" : "410-555-1234",
    "birthdate" : "1983-03-15",
    "other" : 
}
```

### Data Formats

The following are suggested formats for data types:

#### Date - `YYYY-MM-DD`

Examples: `2019-09-01`, `1983-03-15`

#### Date/Time - `YYYY-MM-DD HH:ii` - Use 24-hour time format.

Examples: `2019-09-01 09:00`, `1983-03-15 23:30` 

#### Time - `HH:ii`

Examples: `09:00` (9am); `23:34` (11:34pm)

#### Timezones

It should be assumed ALL timezones are Eastern Standard Time and account for daylight savings.