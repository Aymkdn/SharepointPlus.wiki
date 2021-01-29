If you want to stop a workflow from a Node Server Application, you'll need to install the [`jsdom` module](https://github.com/jsdom/jsdom):

> npm install jsdom

Then the code:
```js
const jsdom = require("jsdom");
const { JSDOM } = jsdom;
const querystring = require("querystring");
const $SP = require("sharepointplus/dist");
const sp = $SP().auth(credentials); // your credentials

// define your parameters below
const itemID = 378;
const workflowName = "_StartWorkflow (Create) (2010)";

sp.list("My List","https://corp.site.com/sites/mine/").getWorkflowID({
  ID:itemID,
  workflowName:workflowName
})
.then(async data => {
  let instance = data.instances[data.instances.length-1];
  // retrieve the page
  let html = await sp.ajax({url:instance.StatusPageUrl});

  // analyse our page to get the 'window' object
  const { window } = new JSDOM(html);

  let params = {};
  params.MSOWebPartPage_PostbackSource = '';
  params.MSOTlPn_SelectedWpId = '';
  params.MSOTlPn_View = 0;
  params.MSOTlPn_ShowSettings = "False";
  params.MSOGallery_SelectedLibrary = '';
  params.MSOGallery_FilterString = '';
  params.MSOTlPn_Button = "none";
  params.__EVENTTARGET = "ctl00$PlaceHolderMain$HtmlAnchorEnd";
  params.__EVENTARGUMENT = "";
  params.MSOSPWebPartManager_DisplayModeName = "Browse";
  params.MSOSPWebPartManager_ExitingDesignMode = 'false';
  params.MSOWebPartPage_Shared = '';
  params.MSOLayout_LayoutChanges = '';
  params.MSOLayout_InDesignMode = '';
  params.MSOSPWebPartManager_OldDisplayModeName = 'Browse';
  params.MSOSPWebPartManager_StartWebPartEditingName = 'false';
  params.MSOSPWebPartManager_EndWebPartEditing = 'false';
  params._maintainWorkspaceScrollPosition = 0;
  params.__REQUESTDIGEST = window.document.getElementById("__REQUESTDIGEST").value;
  params.__VIEWSTATE = window.document.getElementById("__VIEWSTATE").value ;
  params.__VIEWSTATEGENERATOR = window.document.getElementById("__VIEWSTATEGENERATOR").value;
  params.__SCROLLPOSITIONX = 0;
  params.__SCROLLPOSITIONY = 0;
  params.__EVENTVALIDATION = window.document.getElementById("__EVENTVALIDATION").value;
  params["ctl00$PlaceHolderMain$WorkflowInstanceID"] = instance.Id;
  params["ctl00$PlaceHolderMain$WorkflowInstanceName"] = '';
  params["ctl00$PlaceHolderMain$CachedTaskQueryString"] = '';
  params["ctl00$PlaceHolderMain$CachedHistoryQueryString"] = '';

  // call the page to stop the workflow
  let res = await sp.ajax({
    url:instance.StatusPageUrl,
    method:'POST',
    headers:{
      'Content-Type': 'application/x-www-form-urlencoded'
    },
    body:querystring.stringify(params)
  });

  // you can display the result 'res' and see the page contains an error
})
.catch(console.log)

```