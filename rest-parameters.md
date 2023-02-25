https://javascript.info/rest-parameters-spread

https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/rest_parameters

```
const response = pm.response.json();

const myFilterArray = [
    {
        "name": "American Airlines Group",
        "website": "https://www.aa.com"
    },
    {
        "name": "American Axle & Manufacturing",
        "website": "https://www.aam.com"
    },
    {
        "name": "American Equity Investment Life Holding",
        "website": "https://www.american-equity.com"
    },
    {
        "name": "American Family Insurance Group",
        "website": "https://www.amfam.com"
    },
    {
        "name": "American Water Works",
        "website": "https://www.amwater.com"
    },
    {
        "name": "Ameriprise Financial",
        "website": "https://www.ameriprise.com"
    },
    {
        "name": "Amica Mutual Insurance",
        "website": "https://www.amica.com"
    },
    {
        "name": "Amkor Technology",
        "website": "https://www.amkor.com"
    },
    {
        "name": "Andersons",
        "website": "https://www.andersonsinc.com"
    },
    {
        "name": "Anixter International",
        "website": "https://www.anixter.com"
    },
    {
        "name": "AptarGroup",
        "website": "https://www.aptar.com"
    },
    {
        "name": "Archer Daniels Midland",
        "website": "https://www.adm.com"
    },
    {
        "name": "Arthur J. Gallagher",
        "website": "https://www.ajg.com"
    },
    {
        "name": "Ball",
        "website": "https://www.ball.com"
    },
    {
        "name": "Bank of America Corp.",
        "website": "https://www.bankofamerica.com"
    },
    {
        "name": "Baxter International",
        "website": "https://www.baxter.com"
    },
    {
        "name": "Beacon Roofing Supply",
        "website": "https://www.becn.com"
    },
    {
        "name": "Belden",
        "website": "https://www.belden.com"
    },
    {
        "name": "Benchmark Electronics",
        "website": "https://www.bench.com"
    },
    {
        "name": "Blackstone Group",
        "website": "https://www.blackstone.com"
    },
    {
        "name": "Bloomin' Brands",
        "website": "https://www.bloominbrands.com"
    },
    {
        "name": "Bockmanninc",
        "website": "http://www.bockmanninc.com"
    },
    {
        "name": "Boise Cascade",
        "website": "https://www.bc.com"
    },
    {
        "name": "Booz Allen Hamilton Holding",
        "website": "https://www.boozallen.com"
    },
    {
        "name": "Bristol-Myers Squibb",
        "website": "https://www.bms.com"
    },
    {
        "name": "Broadcom",
        "website": "https://www.broadcom.com"
    },
    {
        "name": "Broadridge Financial Solutions",
        "website": "https://www.broadridge.com"
    },
    {
        "name": "Brookdale Senior Living",
        "website": "https://www.brookdale.com"
    },
    {
        "name": "Brunswick",
        "website": "https://www.brunswick.com"
    },
    {
        "name": "BWX Technologies",
        "website": "www.bwxt.com"
    },
    {
        "name": "C.H. Robinson Worldwide",
        "website": "https://www.chrobinson.com"
    },
    {
        "name": "C.R. Bard",
        "website": "https://www.crbard.com"
    },
    {
        "name": "CACI International",
        "website": "https://www.caci.com"
    },
    {
        "name": "Caesars Entertainment",
        "website": "https://www.caesars.com"
    },
    {
        "name": "Caleres",
        "website": "https://www.caleres.com"
    },
    {
        "name": "Campbell Soup",
        "website": "https://www.campbellsoupcompany.com"
    },
    {
        "name": "Capital One Financial",
        "website": "https://www.capitalone.com"
    },
    {
        "name": "Carlisle",
        "website": "https://www.carlisle.com"
    },
    {
        "name": "Carlyle Group",
        "website": "https://www.carlyle.com"
    },
    {
        "name": "Carter's",
        "website": "https://www.carters.com"
    },
    {
        "name": "Casey's General Stores",
        "website": "https://www.caseys.com"
    },
    {
        "name": "Caterpillar",
        "website": "https://www.caterpillar.com"
    },
    {
        "name": "CBRE Group",
        "website": "https://www.cbre.com"
    },
    {
        "name": "Centene",
        "website": "https://www.centene.com"
    },
    {
        "name": "CF Industries Holdings",
        "website": "https://www.cfindustries.com"
    },
    {
        "name": "Chico's FAS",
        "website": "https://www.chicosfas.com"
    },
    {
        "name": "Church & Dwight",
        "website": "https://www.churchdwight.com"
    },
    {
        "name": "Cincinnati Financial",
        "website": "https://www.cinfin.com"
    },
    {
        "name": "Cinemark Holdings",
        "website": "https://www.cinemark.com"
    },
    {
        "name": "Citigroup",
        "website": "https://www.citigroup.com"
    },
    {
        "name": "Citrix Systems",
        "website": "https://www.citrix.com"
    },
    {
        "name": "Clorox",
        "website": "https://www.thecloroxcompany.com"
    },
    {
        "name": "CMS Energy",
        "website": "https://www.cmsenergy.com"
    },
    {
        "name": "Coca-Cola",
        "website": "https://www.coca-colacompany.com"
    },
    {
        "name": "Coca-Cola Enterprises",
        "website": "https://www.cokecce.com"
    },
    {
        "name": "Columbia Sportswear",
        "website": "https://www.columbia.com"
    },
    {
        "name": "Comerica",
        "website": "https://www.comerica.com"
    },
    {
        "name": "Commercial Metals",
        "website": "https://www.cmc.com"
    },
    {
        "name": "CommScope Holding",
        "website": "https://www.commscope.com"
    },
    {
        "name": "Computer Sciences",
        "website": "https://www.csc.com"
    },
    {
        "name": "Cooper-Standard Holdings",
        "website": "https://www.cooperstandard.com"
    },
    {
        "name": "Core-Mark Holding",
        "website": "https://www.core-mark.com"
    },
    {
        "name": "Corning",
        "website": "https://www.corning.com"
    },
    {
        "name": "Costco",
        "website": "https://www.costco.com"
    },
    {
        "name": "Country Financial",
        "website": "https://www.countryfinancial.com"
    }
];

const result = myFilterArray.map(({name,...rest}) => ({...rest}));

console.log(JSON.stringify(result));


```