1. push an **object** to empty array

```
let notFoundCompanies = []
const companyInputs = [{name:'google'},{name:'microsoft'}]

notFoundCompanies.push(companyInputs[0]);
console.log(JSON.stringify(notFoundCompanies))

```

Result:

```
[{"name":"google"}]

```


2. put **only a field** in an **inputData object**

```
let notFoundCompanies = []
const inputData = [{name:'google', website:'https://google.com'},{name:'microsoft', website:'https://microsoft.com'}]
let tempNames = {
        website: ''
    };

tempNames.website =inputData[0].website
notFoundCompanies.push(tempNames)
console.log(JSON.stringify(notFoundCompanies))
```


```
let tempNames = {
        name: ''
    };
```



Result

```
[{"website":"https://google.com"}]

```