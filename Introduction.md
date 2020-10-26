
# Introduction

This project was born as an attempt to introduce an authentication step in
front of the open-source version of [shiny-server](https://rstudio.com/products/shiny/shiny-server/).
Some times ago, I made a first attempt by using [Http Basic Authentication](https://en.wikipedia.org/wiki/Basic_access_authentication)
using [docker compose with shiny and nginx](https://github.com/cnr-ibba/dockerfiles/tree/master/compose/shiny),
however this solution was not ideal since the HTTP Basic authentication is not
secure even using [https protocol](https://security.stackexchange.com/questions/988/is-basic-auth-secure-if-done-over-https). Moreover there is no session between the
browser and the server, make the authentication persistent until the browser is
closed by the client. Closing and opening again the browser will require an new
authentication and this is the only way to use different credentials to access
different restricted area. Moreover, credentials need to be managed only on the server
side using `openssl` commands, which store credentials in an encrypted file, and
requires that every restricted location is configured properly to check credentials
agains such file: this will be difficult to manage if there are different users
with different accession privileges. For such reasons, I searched for an alternative
way to introduce an authentication process on the top of the shiny server.

> The idea was to introduce a session-based authentication process between the
nginx and shiny layer, using a framework which can manage authentication relying
on databases

After doing some researches over the web, I found in this [tutorial made by pawamoy](https://pawamoy.github.io/posts/django-auth-server-for-shiny/)
a clever solution to implement authentication using the
[Django framework](https://www.djangoproject.com/), so I dediced to following his
guide and implement this version of django-server using docker compose. This
project is not an attempt to substitute the official
rstudio [shiny products](https://rstudio.com/products/shiny/shiny-server/): it
has limitations that the official enterprise software hasn't. This project is
an attempt to provide authentication on top of the [community shiny server](https://rstudio.com/products/shiny/download-server/)
using only open source solutions.

## Shiny authentication alternatives

### The official rstudio solutions

The [Rstudio](https://rstudio.com/) company privide the enterprise version of
the software made available to the community. The can support customers and they
provide additional features, for example the authentication layer is integrated
natively and easy to configure. Updates are managed by Rstudio team and shiny
application can scale-up relying on users need

- [shinyapps.io](https://www.shinyapps.io/): This is the PaaS version of shiny
  server, people can create accounts, uploading their application directly using
  rstudio with `rsconnect` package. There's a free plan for sharing up to 5
  applications for a total of 25 hours of execution
- [Shiny Server Pro](https://rstudio.com/products/shiny-server-pro/): This is
  the commercial version of shiny server. It can be installed on customers servers
  and it implements authentication, tune performance, monitor resource utilization.
  Currently this is not more implemented, customers are encouraged to migrate to
- [RStudio Connect](https://rstudio.com/products/connect/): This is platform which
  permit to share shiny application, R markdown, Jupiter notebook and more.

### Community solutions

These are other solutions I found to add authentication to shiny applications.
Maybe one of them could be useful to you:

* [polished](https://polished.tech/): This is an R package which add authentication
  to shiny applications relying on [firebase](https://firebase.google.com/). More
  info could be found on their [GitHub site](https://github.com/Tychobra/polished)
  and on this article on [R bloggers](https://github.com/Tychobra/polished)
* [shinyproxy](https://www.shinyproxy.io/): This project add authentication to
  shiny relying on docker, java and shiny. Its customization is very interesting
  since the can support [LDAP authentication](https://www.shinyproxy.io/documentation/configuration/#ldap)
* [shiny-user-auth](https://github.com/McClellandLegge/shiny-user-auth): a simple
  shiny applications wich use modals, bootstrap and SQLite to manage authentication
  with shiny.
* **using iframes**: you could integrate shiny into an html document using iframes,
  as described in this [google group](https://groups.google.com/g/shiny-discuss/c/2VwEWXYJwYs) and in rstudio community forums ([link1](https://support.rstudio.com/hc/en-us/articles/217592607-Can-I-embed-shiny-apps-in-other-websites-e-g-iFrames-),
  [link2](https://community.rstudio.com/t/embed-a-shiny-app-in-a-private-website/19163),
  [link3](https://shiny.oxshef.io/deploy_embedding-shiny-apps.html))

## Using Django for managing authentication

### Community solutions

[Django authentication](https://docs.djangoproject.com/en/2.2/topics/auth/) can
handle user, groups, permission and cookie-based user session. It provide instruments
for dealing with users, like password reset or profile management. Moreover
django add some [security features](https://docs.djangoproject.com/en/2.2/topics/security/)
which made this framework reliable. Here are some attemps to manage shiny server
using django:

* [djangocms-shiny-app](https://pypi.org/project/djangocms-shiny-app/0.1.3/): which
  add shiny to a django with CMS specific features
* [django-serve-shiny](https://github.com/ksmeeks0001/django-serve-shiny): which
  permits to pass data from django to a shiny application

### The pawamoy's solution

In [this guide](https://pawamoy.github.io/posts/django-auth-server-for-shiny/), the
author wraps the shiny server application using iframe in a single django view, and
manages the following websocket requests between the client and the shiny server
using NgINX. By configuring NgINX to do
[external authentication](https://docs.nginx.com/nginx/admin-guide/security-controls/configuring-subrequest-authentication/)
relying on django server, we can determine if the client has access to the shiny
websocket requests or not.

## Enhance shiny authentication relying on django models

Despite the pawamoy solution addresses the main problem I have (add an authentication
layer to shiny), I need to better structure this solution by adding those features:

* structure the project with **docker-compose**: this will ensure reproducibility
  in my testing and production environments, and I found that is easier to configure
  an manage compared to install everything in a single docker image or virtual machine
* ensure **authentication per application**: relying on django-models and
  django-authentication, I want to grant access to single application. Or defining
  public application (applications which don't require user authentication)
* **accessing application directly** (like https://shiny.rstudio.com/gallery/ does):
  in such way I can avoid the django container itself and display the application in
  the whole page, while the authentication is called behind
* **costomize layout**: structure the django application views with bootstrap

These features are implemented in the current
[shiny-server](https://github.com/cnr-ibba/shiny-server) application project
