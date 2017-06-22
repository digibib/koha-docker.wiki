# Introduction

Koha-docker is a toolset to build a containerized (self-contained environment) version of Koha, the Open Source Library Management system. [koha-community.org](koha-community.org). Its purpose is to keep an up-to-date and simple setup of Koha for production use. It is developed by Oslo Public Library, as part of their larger open source library application stack LS.ext (Library system extended) maintained on github: [LS.ext](https://github.com/digibib/ls.ext).

If you don't want to build the Docker image yourself we automatically build and push new versions of the image to [Docker Hub Registry](https://registry.hub.docker.com/u/digibib/koha/) from pushes to master branch on [this GitHub repository](https://github.com/digibib/koha-docker). New images are given tags that correspond to the git head revisions in the git repo. See the section [[Using the Koha Docker image]] for more information.

* [[System Overview]]
* [[Setup]]
* [[Environment and Configuration]]
* [[Development]]
* [[Patching or Building]]
* [[Using the Koha Docker image]]
* [[Troubleshooting]]