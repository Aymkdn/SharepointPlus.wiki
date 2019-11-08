### WORK IN PROGRESS - NO FINISHED YET

I'm using SharepointPlus in all my projects with Vue + Webpack ([`vue-cli`](https://github.com/vuejs/vue-cli)). Based on [issue #125](https://github.com/Aymkdn/SharepointPlus/issues/125) I'll provide a few snippets/explanations on how I deal with Sharepoint 2013 On-Promise and SharepointPlus/Vue/Webpack.

## Webpack configuration

I have configured several things in my Webpack, some because of the Sharepoint environment, and some others that are more specific for SharepointPlus.

  1. I [self-signe a HTTPS certificate](https://blog.kodono.info/wordpress/2018/08/23/create-a-self-signed-certificate-for-localhost-testing-with-ie11-and-webpack/) for my dev server;
  2. I change [`optimization.splitChunks.automaticNameDelimiter`](https://webpack.js.org/plugins/split-chunks-plugin/#splitchunksautomaticnamedelimiter) to use the delimiter `.`, because the default `~` will cause issues with Sharepoint document libraries : 
```javascript
{
  [...]
  optimization:{
    splitChunks:{
      automaticNameDelimiter:'.'
    }
  }
}
```
  3. I use the [ignorePlugin](https://webpack.js.org/plugins/ignore-plugin/) to ignore modules `sp-request` and `xmldom` :  
```javascript
{
  [...]
  plugins:[
    new webpack.IgnorePlugin(/^sp-request$/),
    new webpack.IgnorePlugin(/^xmldom$/)
  ]
}
```

## `index.js`

In my main `index.js` file I import SharepointPlus : 
```javascript
import $SP from 'sharepointplus'
```

For a Vue project, my file looks like that:
```javascript
import Vue from 'vue'
import $SP from 'sharepointplus'

// load main App
import App from './app/Index.vue'

// `window.L_Menu_BaseUrl` is one of the ways for SharepointPlus to find the URL of the current website
// when working with the dev server, it doesn't have this information, so I just use the below code
if (typeof window.L_Menu_BaseUrl==="undefined") {
  // `process.env.VUE_APP_SHAREPOINT` is environment variable defined when I create my project
  window.L_Menu_BaseUrl=process.env.VUE_APP_SHAREPOINT;
}

new Vue({
  render: h => h(App)
}).$mount('#app')
```

Then, in my `./app/Index.vue`, I can call `$SP()` and run all the SharepointPlus commands.

## Sharepoint and `index.html`

My environment is a Sharepoint 2013 On-Promise. To develop my webapps, I configured different things.

### `Debug.aspx`

On this page, I've just defined a switch button which will add a *"dev mode"* cookie. My app will then check if a *"dev mode"* cookie exists for the user, and if yes, it will get the resources from the local dev server instead of getting them from the Sharepoint server.

### `index.html`

I have two modes when I publish a project to Sharepoint: `dev` and `production`.

My `index.html` template looks like the below in my Vue project:
```html
<% if (process.env.VUE_APP_MODE==="dev" || process.env.NODE_ENV === "development") { %>
<!-- I display a "development mode" message at the top to know when the code is not in "production" mode yet -->
<small id="devmode" style="display:none;position:fixed;top:9px;color:white;z-index:1;">development mode</small>
<!-- my app is loaded in div#app -->
<div id="app"></div>
<script>
// I use a function `loadExt` to load my JS/CSS resources
function loadExt(e,t){var s=this;s.files=e,s.js=[],s.head=document.getElementsByTagName("head")[0],s.after=t||function(){},s.loadStyle=function(e){var t=document.createElement("link");t.rel="stylesheet",t.type="text/css",t.href=e,s.head.appendChild(t)},s.loadScript=function(e){var t=document.createElement("script");t.type="text/javascript",t.src=s.js[e];var a=function(){++e<s.js.length?s.loadScript(e):s.after()};t.onload=function(){a()},s.head.appendChild(t)};for(var a=0;a<s.files.length;a++)/\.js$|\.js\?/.test(s.files[a])&&s.js.push(s.files[a]),/\.css$|\.css\?/.test(s.files[a])&&s.loadStyle(s.files[a]);s.js.length>0?s.loadScript(0):s.after()}

// I check if the "dev mode" cookie is active for the current user
var devMode = (document.cookie.indexOf("<%= process.env.VUE_APP_PACKAGE_NAME %>DevMode=true") !== -1);
// if the devMode is active, then I load the resources from the local server
if (devMode) {
  document.querySelector('#devmode').style.display='block';
  loadExt([
    "<%= process.env.VUE_APP_LOCALHOST %>/js/chunk-common.js",
    "<%= process.env.VUE_APP_LOCALHOST %>/js/chunk-index-vendors.js",
    "<%= process.env.VUE_APP_LOCALHOST %>/js/index.js",
    ])
} else {
  // otherwise, we let htmlWebpackPlugin add the JS/CSS resources
  loadExt([
  <% for (var css in htmlWebpackPlugin.files.css) { %>"<%= htmlWebpackPlugin.files.css[css] %>",<% } %>
  <% for (var chunk in htmlWebpackPlugin.files.chunks) { %>"<%= htmlWebpackPlugin.files.chunks[chunk].entry %>",<% } %>
  ])
}
</script>
<% } else { %>
<!-- below it's the normal code we should 
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, user-scalable=no, minimal-ui">
    <title>Index</title>
  </head>
  <body>
    <noscript>
      <strong>We're sorry but this app doesn't work properly without JavaScript enabled. Please enable it to continue.</strong>
    </noscript>
    <div id="app"></div>
    <!-- built files will be auto injected -->
  </body>
</html>
<% } %>
```