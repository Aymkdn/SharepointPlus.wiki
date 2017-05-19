It can be a bit tricky to retrieve a Term Set. Hopefully, SharepointPlus (from v4.1) can help you.

# Retrieve the Taxonomy Properties from the Managed Metadata column

After you have created your term set, and after you have added a Managed Metadata column into your list, you'll be able to retrieve the properties for the term set defined for your Managed Metadata column.

To do so, you need to get the info for your list. Below is an example with a list called _My_List_ and a Managed Metadata column called _Tags_:
```javascript
var taxonomyConfiguration = {sspId:"", termSetId:""};
$SP().list("My_List").info(function(fields) {
  for (var i=0; i<fields.length; i++) {
    if (fields[i]["DisplayName"] === "Tags") {
      console.log("sspId => ",fields[i].Property.SspId);
      console.log("termSetId => ",fields[i].Property.TermSetId);
      taxonomyConfiguration.sspId = fields[i].Property.SspId;
      taxonomyConfiguration.termSetId = fields[i].Property.TermSetId;
    }
  }
});
```

# Retrieve Term Set

## Using SOAP Web Services

Now that you have **sspId** (note the 'I' in upper case) and **termSetId**, you can get the term set properties.

While retrieving the XML from the server, you'll find some unobvious names for properties. Here some tips:
> Property `a9` is the `termId`   
> Property `a32` is the `termName`   
> Property `a25` is the `parentTermId`   
> Property `a69` is `true` when there are children

Below is the valid code (using `Promise`) that will return all your terms in your set:
```javascript
function getAllTerms() {
  $SP().webService({
    service:"TaxonomyClientService",
    operation:"GetChildTermsInTermSet",
    webURL:"https://educate.one.dell.com",
    soapURL:"http://schemas.microsoft.com/sharepoint/taxonomy/soap/",
    properties:{
      sspId:taxonomyConfiguration.sspId,
      lcid:1033,
      termSetId:taxonomyConfiguration.termSetId
    }
  }).then(function(data) {
    return parseTermXML(data.querySelector('GetChildTermsInTermSetResult'))
  }).then(function(terms) {
    console.log("All the terms => ",terms)
  })
}

// data is the content returned by the server
function parseTermXML(data) {
  return new Promise(function(resolve, reject) {
    var domParser, xml, t, i, terms=[];
    // parse the result to XML
    domParser = new window.DOMParser();
    xml = data.firstChild.nodeValue;
    xml = domParser.parseFromString(xml, "text/xml");
    t = xml.querySelectorAll('T');
    if (t.length === 0) resolve(terms);
    else {
      for (i=0; i<t.length; i++) {
        terms.push({
          Name:t[i].querySelector('TL').getAttribute("a32"),
          ID:t[i].getAttribute("a9"),
          Children:(t[i].querySelector('TM').getAttribute("a69") == "true" ? [] : null)
        });
      }

      // if we have children, then we find them
      var dfd = Promise.resolve();
      var res = terms.map(function(term) {
        dfd = dfd.then(function() {
          if (term.Children === null) {
            term.Children=[];
            return Promise.resolve(term);
          } else {
            return getTerm(term).then(function(children) {
              term.Children = children;
              return Promise.resolve(term);
            })
          }
        });
        return dfd
      });
      Promise.all(res).then(function(terms) {
        resolve(terms)
      })
    }
  })
}

// get sub terms
function getTerm(term) {
  return $SP().webService({
    service:"TaxonomyClientService",
    operation:"GetChildTermsInTerm",
    webURL:"https://educate.one.dell.com",
    soapURL:"http://schemas.microsoft.com/sharepoint/taxonomy/soap/",
    properties:{
      sspId:taxonomyConfiguration.sspId,
      lcid:1033,
      termSetId:taxonomyConfiguration.termSetId,
      termId:term.ID
    }
  }).then(function(data) {
    return parseTermXML(data.querySelector('GetChildTermsInTermResult'))
  })
}

getAllTerms();
```

The downside with using SOAP Web Service is we need to do **one request by group of terms**. So depending how big is your term store, it couldn't be a good solution.

## Hacking JSOM

On [this blog post](https://www.habaneroconsulting.com/insights/returning-a-sharepoint-2013-termset-in-a-tree-structure-using-javascript) you can have an interesting method to get terms from JSON, or [from Stackoverflow too](https://sharepoint.stackexchange.com/a/159253/17341). It's more elegant because it permits to retrieve all the terms with 1 request.