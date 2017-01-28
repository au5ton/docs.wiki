# GradeSpeed (ParentStudentConnect)
Houston ISD uses GradeSpeed for their students to access their grades. Other districts may use the same software, so the base URL used in the writing of this documentation is below.

Base URL: `apps.houstonisd.org/ParentStudentConnect/`

## Authentication

### `GET /`
#### Situation 1
##### Request
Empty, cookie is null
##### Reponse
Status: 200 OK;
`Set-Cookie` header contains session id information.
```
ASP.NET_SessionId=zfstv242222wat45222falfb; path=/; HttpOnly
```

---

### `POST /login.aspx`
#### Form data
> ctl00$ContentArea$txtUserName &rarr; student username

> ctl00$ContentArea$txtPassword &rarr; student password

> ctl00$ContentArea$btnLogin &rarr; Login

> some other random form elements, not sure if necessary or not.

Include Cookie data from `/` to proceed.

### Situation 1
#### Request
Wrong credentials in form data
#### Reponse
Status: 200 OK;

`Location` header is empty/nonexistant to prevent redirection

### Situation 2
#### Request
Correct credentials in form data
#### Reponse
Status: 302 Found;

`Set-Cookie` header contains valid `.ASPXAUTH` cookie and potentially others;
`Location` header contains "/ParentStudentConnect/default.aspx", redirecting you to the home page to see your grades