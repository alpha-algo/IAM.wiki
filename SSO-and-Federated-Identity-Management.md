SSO and Federated Identity Management 

It is essentially an arrangement that can be made among multiple organizations that let subscribers use the same identification data to obtain access to an application, program, and even the networks of all members of the group. This is the important difference between SSO and Federated Identity. While SSO allows a single authentication credential to access different systems within a single organization, a federated identity management system provides single access to multiple systems across different enterprises. In such a system, users do not provide credentials directly to a web application, only to the FIM system itself.


From <https://doubleoctopus.com/blog/federated-identity-vs-sso/> 

Authentication: process of an entity (the Principal) proving its identity to another entity (the System).
Single Sign On (SSO): characteristic of an authentication mechanism that relates to the user’s identity being used to provide access across multiple Service Providers.
Federation: common standards and protocols to manage and map user identities between Identity Providers across organizations (and security domains) via trust relationships (usually established via digital signatures, encryption, and PKI).

From <https://medium.com/@robert.broeckelmann/authentication-vs-federation-vs-sso-9586b06b1380> 


How SSO work across different security domain ?


Take an example of gmail and youtube. Once you logiin into gmail, youtube automatically allow you to signin 


The cookies are set on specific domains. Ex:
setcookie(name,value,expire,path,domain) 
When you log in on gmail, before "mail.google.com", you have been redirected to "accounts.google.com" then to "mail.google.com" so the cookies are on "accounts.google.com" too.
In this case, the domain is "accounts.google.com" and the path is "/" (the home path).
When you request "www.youtube.com" then you click on "connection" it requests "accounts.google.com" fast so you can't see this redirection and checks if you have cookies on "accounts.google.com". If so, it checks if the cookies are valid and not expired, or user not banned... Then it redirects you to "www.youtube.com/signin?loginthisSession=Sessionid". This request contains the value of the of sessionid cookie catched from the cookies of "accounts.google.com".
In the last step, "www.youtube.com" logs you and set its own cookie on the domain "www.youtube.com" and saves them.

From <https://stackoverflow.com/questions/11434866/automatic-cookie-single-sign-on-on-multiple-domains-like-google> 

Some more details 

https://stackoverflow.com/questions/37559827/how-youtube-gets-logged-in-to-gmail-account-without-getting-redirected/37565692#37565692


While both gmail and youtube will have their own IdentityToken issued and stored in respective cookies tied to their security domain. 

Accounts.google.com is holding user session that allow user to access any google account (gmail/youtube) using the session key 

Note : local storage in the browser is a shared space across multiple security domain 

