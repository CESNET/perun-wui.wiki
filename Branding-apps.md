## Branding Perun WUI apps ##

Every app is loaded into specified DIV on a HTML page. You can provide own HTML as a header or footer. Custom HTML is included by Apache server side include. Here is an example of Profile app.

```html
<!--#include virtual="UserProfileHeader.shtml" -->
<div id="app-content">
</div>
<!--#include virtual="UserProfileFooter.shtml" --> of app of app of app
```

All branding must be stored locally on HTML page as javascript variable `$perun_config`. Configuration is stored like this:

```javascript
var $perun_config =
 {
   // "property:name:scope" : "value"  
  "rt:defaultQueue" : "someName",  // default queue for bug reporting
  "rt:defaultMail"  : "some@mail.com",  // default mail for bug reporting
  "reCaptcha:publicKey" : "some_key",  // public key for google re-captcha service
  "reCaptcha:skipVos" : "name,name2",  // list of VOs short names to skip captcha for
  "attributesForMemberTables" : "urn,urn2", // list of attr URNs to retrieve with members 
  "attributesForUserTables" : "urn,urn2", // list of attr URNs to retrieve with users
  "namespacesForPreferredGroupNames" : "namespace,namespace2", // list of namespaces for unix groups
  "supportedPasswordNamespaces" : "namespace,namespace2", // namespaces supported for pwd reset
  "brand:logo:[lang]" : "base64 encoded image", // brand logo, "en" lang version must be defined
  "brand:name:[lang]" : "My Brand", // brand name which can be used in text / headings,  "en" lang version must be defined
  "brand:supportMail:[lang]" : "some@mail.com", // support mail for lang, "en" lang version must be defined
  "brand:supportPhone:[lang]" : "some phone number", // support phone for lang, "en" lang version must be defined
  "perunInstanceName" : "My Perun", // name of perun instance for tech. report and backup for missing brand name
  "isDevel" : false, // if this instance is "devel"
  "membersGroupName" : "members", // which group names has special meaning
  "wayf:groups" : { wayf config object }, // option groups for WAYF
  "wayf:spDsUrl" : "", //
  "wayf:spLogoutUrl" : "", //
  "wayf:feedUrl" : "", //
  "wayf:cert:hosts" : "", //
  "language:supported" : "cs,en", // supported languages on perun instance
  "language:flags:[lang]" : "base64 encoded flag image", // flags for languages
 }
```

TODO - add header, footer, language switching options, app plugs