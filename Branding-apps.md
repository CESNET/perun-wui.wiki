## Branding Perun WUI apps ##

### Goal ###

Is to unify UI design using shared "brand" among Perun different Perun apps, which user relate to existing organization / project he participate. Brand overlap scope of a single VO, since user can be member of many, which all belongs to the same organization.

We basically want to allow customization of a brand specific things like logo, brand name, contact, support contact, app header, app footer, app languages. It's already possible to customize registration form and notifications.

### How to setup own brand ###

Every app is loaded into specified DIV on a HTML page. You can provide own HTML as a header or footer. Custom HTML is included by Apache server side include. Here is an example of Profile app.

```html
<!--#include virtual="UserProfileHeader.shtml" -->
<div id="app-content">
</div>
<!--#include virtual="UserProfileFooter.shtml" -->
```

All branding must be stored locally on HTML page as a javascript variable `$perun_config`. Configuration is stored like this:

```javascript
$perun_config = {
   // format is "propertyName.scope" : "value"   
   // ALL VALUES MUST BE ONLY STRINGS !!!

   // you mostly provide following (when not set, Perun default is used):

  "brand.logo.[lang]" : "base64 encoded image", // brand logo, "en" lang version must be defined
  "brand.name.[lang]" : "My Brand", // brand name which can be used in text / headings,
  "brand.supportMail.[lang]" : "some@mail.com", // support mail for lang
  "brand.supportPhone.[lang]" : "some phone number", // support phone for lang

  "header.disabled" : "false",  // disable generic header
  "footer.disabled" : "true",   // disable generic footer

  // supported native languages (other than "en", which is default )
  "language.supported" : "cs",
  "language.flags.[lang]" : "base64 encoded flag image", 
  "language.switch.disabled" : "false",

  // You can use our RequestTracking system, for users bug reports
  "rt.defaultQueue" : "someName",       // default queue for bug reporting
  "rt.defaultMail"  : "some@mail.com",  // default mail for bug reporting

  // Next is rather technical and we will set this up for you based on your answers to our questions
  // But LD;DR you can show users only data/settings related to your services

  "reCaptcha.publicKey" : "some_key",  // public key for google re-captcha service
  "reCaptcha.skipVos" : "name,name2",  // list of VOs short names to skip captcha for
  "attributesForMemberTables" : "urn,urn2", // list of attr URNs to retrieve with members 
  "attributesForUserTables" : "urn,urn2", // list of attr URNs to retrieve with users
  "namespacesForPreferredGroupNames" : "namespace,namespace2", // list of namespaces for unix groups
  "supportedPasswordNamespaces" : "namespace,namespace2", // namespaces supported for pwd reset
  "perunInstanceName" : "My Perun", // name of perun instance for tech. report and backup for missing brand name
  "isDevel" : false, // if this instance is "devel"
  "membersGroupName" : "members", // which group names has special meaning
  "wayf.groups" : { wayf config object }, // option groups for WAYF
  "wayf.spDsUrl" : "",
  "wayf.spLogoutUrl" : "",
  "wayf.feedUrl" : "",
  "wayf.feedImagesUrl" : "",
  "wayf.cert.hosts" : "",

  // TODO - aplication plugs

 }
```

### How will user get to branded version of App ###

Which brand will be displayed to user depends on URL he uses. It's your responsibility to provide users with correct links !

URL structure for all apps is following: `https://server/authentication_method/brand_name/app_name/`

So, to get to user profile with Cesnet branding using certificate for authentication you must visit `https://server/cert/cesnet/profile/`