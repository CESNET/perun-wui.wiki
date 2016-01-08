# Perun WUI #

This project consist of modules, which are considered as separated apps. They all depends on module ``perun-wui-core``, which provides base functionality related to Perun.

#### Project structure and apps purpose ####

* [[perun-wui-core]]
* [[perun-wui-profile]]
* [[perun-wui-registrar]]
* [[perun-wui-consolidator]]
* [[perun-wui-cabinet]] (postponed)
* [[perun-wui-wayf]]
* [[perun-wui-admin]]

#### Topics ####

* [[Build and deploy]]
* [[Brading apps]]
 
#### perun-wui-core ####

Base module, which provides required infrastructure to other modules like model object definitions, client side of Peruns API, classes with helping methods, authorization, session information and custom widgets with modified design and functionality.

* [[Perun Client API]]
* [[TODO|WUI Core]]

#### perun-wui-admin ####

Main administrative interface to Perun, which is used to manage virtual organizations, groups, users, resources and their services.

* [[TODO|WUI Admin]]

#### perun-wui-consolidator ####

Is an application used for joining different user identities (represented by different authentication systems) into single user account in Perun. It supports federated identity (IdP / SAML), kerberos, certificate and social identity (Google/Facebook/...) using proxy IdP (fed identity). In conjuction with perun-wui-registrar it can also join anonymous identity used on registration form.

#### perun-wui-cabinet ####

An application used to report published research papers and publications which include acknowledgement to resource providers, which can then give users benefits (priority in computational queues, bigger data quotas etc.).

* [[TODO|WUI Cabinet]]

#### perun-wui-registrar ####

This application allows users to register or extend membership in virtual organizations or groups. It is used to gather personal or technical data about user required by administrators and resource providers. It's meant to be most user friendly app of all, supports multiple authentication, different devices, highly configurable registration form with sane defaults. 

* [[TODO|WUI Registrar]]