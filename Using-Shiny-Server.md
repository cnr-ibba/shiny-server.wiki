
# Using Shiny-Server

Shiny-server application is able to manage multiple shiny applications. Each application
is registered in the Django admin site and could be assigned to specific users (or
groups of users) in order to restrict access to private applications. Public applications
could be accessed without user authentication.
The shiny server doesn't have any R libraries installed (for more information,
see the [packages.txt][packages-txt] file). In order to add a new shiny application
to the shiny-server, you need to install the required R dependencies: this could be
easily done using [packrat][packrat] or using [renv][renv] (the new dependency
management system for R).

## Create an application using packrat

> **Note**: While `packrat` is still supported, it's recommended to use [renv][renv]
> for new projects, as it is the modern dependency management system for R.
> The instructions below are maintained for legacy projects using `packrat`.

`packrat` is a dependency management tool that creates isolated environments for R projects. A project
using `packrat` can manage package versions independently of the main or
global R instance. In this way, we can deal with complex dependencies in each project,
avoiding dependency and version issues that could arise when dealing with
different library requirements. Moreover, we can add a new shiny application to
our `shiny-server` without installing dependencies in the `shiny` docker image.
The easiest way to import a shiny project into `shiny-server` is to start a new
shiny project in *RStudio* and enable the `packrat` option during project creation:

![Use packrat](images/use_packrat.png)

Packrat can track the downloaded package (`*.tar.gz`) in our project. In order to
save space we can configure packrat to ignore package sources:

![Configure packrat](images/configure_packrat.png)

After that, you can install (and remove) required packages with the `install.packages()`
command as usual: every downloaded package will be installed in the project directory
instead of the default *R library path*.

### Make a snapshot of the installed packages

In order to track your project packages, and reinstall the same packages version
in our `shiny-server`, we need to do a snapshot of our packages in *R terminal* with:

```r
packrat::snapshot()
```

This command will track all our dependencies in the `packrat` local database. This
database should be tracked with repository in order to install the same package
versions in our `shiny-server` (or to be portable and reproducible in general by other users).
Remember to call `packrat::snapshot()` every time you need to add / remove a R
package in your project, in order to track the latest library changes.

For more information on `packrat`, please see the [official site][packrat]
or follow the [walkthrough guide][packrat-walkthrough].

## Create an application using renv

[renv][renv] is the modern successor to `packrat` and is now the recommended
approach for managing R package dependencies. It provides a more robust and
user-friendly experience with better performance and features.

### Key advantages of renv

- **Faster and more reliable**: Improved caching and dependency resolution
- **Better integration**: Native support in modern RStudio versions
- **Actively maintained**: Regular updates and improvements from the RStudio/Posit team
- **Simpler workflow**: More intuitive commands and better error messages

### Creating a renv project

To create a new shiny application using `renv`, start a new shiny project in
*RStudio*. The `renv` package should be available by default in recent RStudio versions:

![Use renv](images/use_renv.png)

An alternative is to install `renv` manually if it's not already available, or you
haven't started the project with *renv* yet:

```r
renv::init()
```

This will create an isolated library for your project and scan your code for
dependencies. After initialization, you can install packages with
`renv::install()`, and they will be installed in the project-specific library.

### Taking a snapshot

Similar to `packrat`, you need to capture your project dependencies with:

```r
renv::snapshot()
```

This records all installed packages and their versions in a `renv.lock` file,
which should be tracked in version control. Remember to call `renv::snapshot()`
whenever you add or remove packages from your project.

For more information on `renv`, please see the [official site][renv]
or follow the [introduction vignette][renv-intro].

## Add a new application

### Install project dependencies using packrat

In order to add your `packrat` application to `shiny-server`, you need to add your project
folder into the `shiny-apps` folder of the `shiny-server` instance. Please remember
to use a **safe-url** name since the project name will be used as a location by
`shiny-server`. Next, from `shiny-server` project root directory, open a new terminal
using the `shiny` docker container with `docker-compose`:

```bash
docker-compose run --rm --user $(id --user):$(id --group) shiny-4.5 /bin/bash
```

the `--user $(id --user):$(id --group)` option is required to execute command as
your local user inside the docker container, instead of executing commands using
the default `shiny` user (which doesn't have write permission required to install
your dependencies in your project repository).
In this example we are using the `shiny-4.5` image, which relies on R 4.5: you
can change it according to the R version used in your project.

Navigate to the `/srv/shiny-server` folder and search for your project directory
(all project/folder inside the `shiny-apps` directory will be mounted inside
`/srv/shiny-server` directory in the `shiny` container. See the volume option
in the [docker-compose.yml][docker-compose-yml] file of `shiny-server`
project).

For example, I have cloned the [PCAetude][pcaetude]
project in my `shiny-apps` directory and I need to enter into the `/srv/shiny-server/PCAetude`
directory inside my `shiny` container. Inside the project directory (`PCAetude`),
start a new R terminal and call the restore command for your dependency manager:

```r
packrat::restore()
```

This will install all your project dependencies using the same R version used by the
`shiny-server`. After that you can leave R and bash terminal as usual by typing `q()`
and `exit` on R and bash terminals respectively.

### Install project dependencies using renv

Like the `packrat` instructions, start a new bash terminal in the `shiny` container:
this time you don't need to specify the `--user` option since `shiny-server` manages
permissions using the `shiny` user:

```bash
docker compose run --rm shiny-4.5 /bin/bash
```

Navigate to the `/srv/shiny-server` folder and search for your project directory
as described in the previous section. Inside the shiny application directory,
start a new R terminal and call the restore command for `renv:

```r
renv::restore()
```

This will install all your project dependencies using the same R version used by the
`shiny-server` container. After that you can leave R and bash terminal as usual by
typing `q()` and `exit` on R and bash terminals respectively.

### Configure access with Django

Now log-in into the Django admin site and navigate to the `Serve/Shiny apps` location
(<http://localhost:22080/admin/serve/shinyapp/>). Click on `ADD SHINY APP` button
in the admin page, as shown in the following figure:

![Add new app](images/add_new_app.png)

In the following form, location **must** start with `/shiny-4.0/` or `/shiny-4.5/`,
according to the R version used in the shiny application, and followed by your project directory name, in my case `/shiny-4.5/PCAetude`

> Note: the initial `/shiny-4.0/` or `/shiny-4.5/` location is required by the
> NgINX container in order to forward client requests to the shiny server. This
> location is enforced by the R version declared in this application form and
> required by the shiny application.

![Add new app 2](images/add_new_app2.png)

Other fields are required for shiny application description. You can upload a
thumbnail to preview you application using Django and set application ownership
by selecting users and groups which can display your new shiny application.
The `is public` option is required if you need to show your shiny application
without user login (public application).

After saving, your new application will be part of the application list:

![Application list](images/app_list.png)

And could be accessed directly, using the link provided in the location field
(in my example, <http://localhost:22080/shiny-4.5/PCAetude/>). User credentials will be
evaluated by *NgINX* and *Django*: you won't be able to see a private application
without logging

![Account login](images/accoun_login.png)

<!-- Reference-style links -->

[packrat]: https://rstudio.github.io/packrat/
[renv]: https://rstudio.github.io/renv/
[packages-txt]: https://github.com/cnr-ibba/shiny-server/blob/master/shiny/packages.txt
[packrat-walkthrough]: https://rstudio.github.io/packrat/walkthrough.html
[renv-intro]: https://rstudio.github.io/renv/articles/renv.html
[docker-compose-yml]: https://github.com/cnr-ibba/shiny-server/blob/3a8e3639e5504477b9eab267a6126059d46c7f37/docker-compose.yml#L9
[pcaetude]: https://github.com/bunop/shiny-PCAetude
