https://stackoverflow.com/questions/31005396/filter-array-of-objects-with-another-array-of-objects


### Given
- an array of name and website
- an array of name

### When 

I want to filter the array `nameAndWebsite` if it has any `name` matching

```
// Online Javascript Editor for free
// Write, Edit and Run your Javascript code using JS Online Compiler

const nameAndWebsite = ;

console.log(typeof nameAndWebsite);

const myFilter = [{"name":"American Airlines Group"},{"name":"American Axle & Manufacturing"},{"name":"American Eagle Outfitters"},{"name":"American Equity Investment Life Holding"},{"name":"American Family Insurance Group"},{"name":"American National Insurance"},{"name":"American Tire Distributors Holdings"},{"name":"American Water Works"},{"name":"Ameriprise Financial"},{"name":"Amica Mutual Insurance"},{"name":"Amkor Technology"},{"name":"AmTrust Financial Services"},{"name":"Anadarko Petroleum"},{"name":"Andersons"},{"name":"Anixter International"},{"name":"Anthem"},{"name":"Apache"},{"name":"AptarGroup"},{"name":"Arch Coal"},{"name":"Archer Daniels Midland"},{"name":"ARRIS Group"},{"name":"Arthur J. Gallagher"},{"name":"Ascena Retail Group"},{"name":"Avon Products"},{"name":"Axiall"},{"name":"Ball"},{"name":"Bank of America Corp."},{"name":"Bank of New York Mellon Corp."},{"name":"Barnes & Noble"},{"name":"Baxter International"},{"name":"BB&T Corp."},{"name":"Beacon Roofing Supply"},{"name":"Becton Dickinson"},{"name":"Belden"},{"name":"Bemis"},{"name":"Benchmark Electronics"},{"name":"Berry Plastics Group"},{"name":"Big Heart Pet Brands"},{"name":"Blackstone Group"},{"name":"Bloomin' Brands"},{"name":"Bockmanninc"},{"name":"Boise Cascade"},{"name":"Bon-Ton Stores"},{"name":"Booz Allen Hamilton Holding"},{"name":"Brink's"},{"name":"Bristol-Myers Squibb"},{"name":"Broadcom"},{"name":"Broadridge Financial Solutions"},{"name":"Brocade Communications Systems"},{"name":"Brookdale Senior Living"},{"name":"Brunswick"},{"name":"Burlington Stores"},{"name":"BWX Technologies"},{"name":"C.H. Robinson Worldwide"},{"name":"C.R. Bard"},{"name":"CA"},{"name":"Cabela's"},{"name":"Cablevision Systems"},{"name":"Cabot Oil & Gas"},{"name":"CACI International"},{"name":"Caesars Entertainment"},{"name":"CalAtlantic Group"},{"name":"Caleres"},{"name":"Calumet Specialty Products Partners"},{"name":"Cameron International"},{"name":"Campbell Soup"},{"name":"Capital One Financial"},{"name":"Carlisle"},{"name":"Carlyle Group"},{"name":"Carpenter Technology"},{"name":"Carter's"},{"name":"Casey's General Stores"},{"name":"Caterpillar"},{"name":"CBRE Group"},{"name":"Centene"},{"name":"CF Industries Holdings"},{"name":"CH2M Hill"},{"name":"Chemtura"},{"name":"Chico's FAS"},{"name":"Chiquita Brands International"},{"name":"Church & Dwight"},{"name":"Cincinnati Financial"},{"name":"Cinemark Holdings"},{"name":"CIT Group"},{"name":"Citigroup"},{"name":"Citrix Systems"},{"name":"Cliffs Natural Resources"},{"name":"Clorox"},{"name":"CMS Energy"},{"name":"Coca-Cola"},{"name":"Coca-Cola Enterprises"},{"name":"Colfax"},{"name":"Columbia Sportswear"},{"name":"Comerica"},{"name":"Commercial Metals"},{"name":"CommScope Holding"},{"name":"Computer Sciences"},{"name":"Con-way"},{"name":"ConAgra Foods"},{"name":"Concho Resources"},{"name":"Consolidated Edison"},{"name":"Cooper Tire & Rubber"},{"name":"Cooper-Standard Holdings"},{"name":"Core-Mark Holding"},{"name":"Corning"},{"name":"Costco"},{"name":"Country Financial"}];

const myArrayFiltered = nameAndWebsite.filter((el) => {
  return myFilter.some((f) => {
    return f.name === el.name ;
  });
});

console.log(JSON.stringify(myArrayFiltered));

```


Other example

https://masteringjs.io/tutorials/fundamentals/filter-object



# scenario 2: I want to filter the array `nameAndWebsite` if it has any `name` *NOT* matching