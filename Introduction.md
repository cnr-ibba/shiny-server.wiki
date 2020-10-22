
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
