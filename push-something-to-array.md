1. push an object to empty array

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