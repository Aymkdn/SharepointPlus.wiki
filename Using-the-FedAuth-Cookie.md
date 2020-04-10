# How to find the FedAuth Cookie

In my company, we have a Sharepoint 2019 OnPremise that uss Azure AD for authentication.

I'm a site collection admin for my Sharepoint website, without any farm/server access. Let's say the URL to Sharepoint is https://aymeric.sp.my-company.com

After [multiple tries](https://github.com/s-KaiNet/node-sp-auth/issues/74) with traditional authentication solutions, I came to the conclusion that I'd have to figure out a new way to connect to my environment with Node JS.

I first used Chrome dev toolbar to track the steps that my browser does when the authentication is required by Sharepoint. Based on it, I've replicated the behavior with Node and using [HTTP Toolkit](https://httptoolkit.tech/javascript).

Here are the different steps to authenticate…

1. First when we try to access to Sharepoint, it returns an error 403 Unauthorized:
> GET https://aymeric.sp.my-company.com/SitePages/Home.aspx [Status Code 403]   

2. We then go to the `/_trust/` section, which will return a status code 302 (redirection):
> GET https://aymeric.sp.my-company.com/_trust/default.aspx?trust=AureAD&ReturnUrl%2f_layouts%2f15%2fAuthenticate.aspx%3fSource%3d%2fhttps%253A%252F%252Faymeric.sp.my-company.com%252FSitePages%252FHome.aspx

3. We are redirected to MicrosoftOnline Login page with the TENANT-ID and some parameters; using the HTML code we get some values from JavaScript and post them:
> GET https://login.microsoftonline.com/TENANT-ID/wsfed?wa=wsignin1.0&wtrealm=urn%3aSharepoint%3afederation&wctx=https%3a%2f%2faymeric.sp.my-company.com%2f_layouts%2f15%2fAuthenticate.aspx%3fSource%3d%2fhttps%253A%252F%252Faymeric.sp.my-company.com%252FSitePages%252FHome.aspx&wreply=https%3a%2f%2faymeric.sp.my-company.com%2f_trust%2fdefault.aspx

4. We post the values to `GetCredentialType` which returns a JSON string that contains a page under `FederationRedirectUrL` that needs to be called:
> POST https://login.microsoftonline.com/common/GetCredentialType?mkt=en-US

5. The federation URL will return a 302 redirection:
> GET https://pf.my-company.com/idp/RANDOM-UNIQUE-ID/prp.wsf?some_params

6. The redirected page will return an `www-authenticate` header with `Negociate`:
> GET https://pf.my-company.com/idp/RANDOM-UNIQUE-ID/resume/idp/prp.ping

7. It appears we use Kerboros, so using [`node-expose-sspi`](https://github.com/jlguenego/node-expose-sspi) we can authenticate to the same page using the correct header – the page will return a form with username and password fields:
> GET https://pf.my-company.com/idp/RANDOM-UNIQUE-ID/resume/idp/prp.ping

8. We post the form from previous response, with correct fields to the provided location:
> POST https://pf.my-company.com/idp/RANDOM-UNIQUE-ID/resume/idp/prp.ping

9. The previous page contained another form that we post:
> POST https://login.microsoftonline.com/login.srf

10. One additional form to post:
> POST https://aymeric.sp.my-company.com/_trust/default.aspx

And finally, the last page returns the FedAuth cookie and the response's headers!

**Note**: during all these steps, it's necessary to get and pass all the cookies provided by each page – without them it will fail.

# What is FedAuth Cookie?

By using this cookie, the Sharepoint will recognize the user.

# JavaScript code

