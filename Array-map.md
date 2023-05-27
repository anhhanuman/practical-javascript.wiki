# problems that I resolved so far

### 1.  I have an `array of string` notFoundCompanyInputs e.g. ['Apple', 'Tesla']

I want to create a new array objects which contain name of these companies e.g. 
```
[
 { name: 'Apple' },
 { name: 'Tesla' }
]
``` 


notFoundCompanyInputs = notFoundCompanyInputs.map(company => ({ name: company }));

create a new array name notFoundCompanyInputs = {

name: company

}

Keyword if you don't remember
`Convert Array of Strings to Array of Objects`


`[JS : Convert Array of Strings to Array of Objects](https://stackoverflow.com/questions/52726504/js-convert-array-of-strings-to-array-of-objects)`
https://stackoverflow.com/questions/52726504/js-convert-array-of-strings-to-array-of-objects


### Other examples:

https://www.digitalocean.com/community/tutorials/4-uses-of-javascripts-arraymap-you-should-know


### 2. how to map a new array of array objects
https://gist.github.com/anhhanuman/740cad13d448c86cc7006732cec4a31d


### How to use Javascript .map() for Array of objects

### use case
#### Create new trasformed array.

```js
let todoList = [ 

{item_name:"Apple", price:"$5", quantity:1, brand_details: {name:"Golden Delicious", location:"San Francisco"}, isChecked:true},

{item_name:"Bannana", price:"$3", quantity:2, brand_details: {name:"Fuji", location:"San Diego"}, isChecked:false},

{item_name:"Pears", price:"$7", quantity:4, brand_details: {name:"Golden Delicious", location:"San Francisco"}, isChecked:true},
                         
{item_name:"Milk", price:"$4", quantity:3, brand_details: {name:"Mother Dairy", location:"California"}, isChecked:false},
                       
];

```

```js
todoList.map(({item_name, price})=>{ 

  return {item_name, price};

});

// [{item_name: "Apple", price: "$5"}
//  {item_name: "Bannana", price: "$3"}
//  {item_name: "Pears", price: "$7"}
//  {item_name: "Milk", price: "$4"}]
```



https://contactmentor.com/javascript-map-array-of-objects/
