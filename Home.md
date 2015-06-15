# Perun WUI #

This project consist of modules, which are considered as separated apps. They all depends on module ``perun-wui-core``, which provides base functionality related to Perun.
 
#### perun-wui-core ####

Base module, which provides required infrastructure to other modules like model object definitions, client side of Peruns API, classes with helping methods, authorization, session information and custom widgets with modified design and functionality.

* [[Perun Client API]]
* [[TODO|WUI Core]]

#### perun-wui-admin ####

Hlavní administrativní rozhraní pro systém Perun, které používají VO/group/facility manažeři pro správu své organizace/skupiny/strojů. Rozhraní slouží i hlavním adminiostátorům Peruna.

* [[TODO|WUI Admin]]

#### perun-wui-consolidator ####

Is an application used for joining different user identities (represented by different authentication systems) into single user account in Perun. It supports federated identity (IdP / SAML), kerberos, certificate and social identity (Google/Facebook/...) using proxy IdP (fed identity). In conjuction with perun-wui-registrar it can also join anonymous identity used on registration form.

#### perun-wui-cabinet ####

Aplikace určená k vykazování vydaných publikací s poděkování poskytovatelům výpočetních zdrojů. Uživatelé s publikacemi mohou být zvýhodněni při přístupu k dalším výpočetním zdrojům daného poskytovatele.

* [[TODO|WUI Cabinet]]

#### perun-wui-registrar ####

Registrar je aplikace sloužící uživatelům k podávání přihlášek (prodlužování členství) do virtuálních organizací a skupin.

* [[TODO|WUI Registrar]]