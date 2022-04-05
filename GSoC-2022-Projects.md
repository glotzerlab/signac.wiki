# <img src="https://raw.githubusercontent.com/glotzerlab/signac/master/doc/images/palette-header.png" width="75" height="58"> signac - Google Summer of Code 2022

## Introduction

This page contains project ideas for students applying to the [Google Summer of Code](https://summerofcode.withgoogle.com/) 2022. We recommend that prospective students [join our Slack workspace](https://signac.io/slack-invite) to discuss project proposals. Be sure to read our [Code of Conduct](https://signac.io/conduct/) - respect is important and you will be working with a team from many backgrounds. Also see the signac project's [Community page](https://docs.signac.io/en/latest/community.html) with our [Contributing guide](https://docs.signac.io/en/latest/community.html#contributions).

## signac Summary

**signac** is a data management framework named after the painter Paul Signac, whose colorful pointillist style resembles a collection of data "points". The **signac** framework is designed to help researchers design, manage, and execute computational studies. The core data management package [**signac**](https://github.com/glotzerlab/signac) helps users track data and metadata for file-based workflows (e.g. large molecular simulations) with features for searchability, collaboration, reproducibility, and archival. 

The companion package [**signac-flow**](https://github.com/glotzerlab/signac-flow) automates workflow submission on high performance computing clusters operated by universities, companies, and federal research labs. The architecture of **signac** is specifically aimed at research, where questions change rapidly, data models are always in flux, and computing infrastructure varies widely from project to project. Portability and fast prototypes are **signac**'s strong suit -- compute some jobs, analyze the outputs, write a paper, and archive the data. The **signac** framework is available for Python 3.6+, can be installed with pip or conda, and is licensed BSD-3.

To learn more about **signac**, check out the [**signac** website](https://signac.io/) and [framework documentation](https://docs.signac.io/). You can also [follow @signacdata on Twitter](https://twitter.com/signacdata).


## Who we are looking for

Above all else, we are looking for an enthusiastic student who is willing to learn and works well with our team. The **signac** framework is written in Python 3 and our organization relies on git, so basic familiarity in both Python and git is valuable. 

We recommend you take a look at a ["good first issue"](https://github.com/search?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22+repo%3Aglotzerlab%2Fsignac+repo%3Aglotzerlab%2Fsignac-flow+repo%3Aglotzerlab%2Fsignac-dashboard+repo%3Aglotzerlab%2Fsignac-docs+repo%3Aglotzerlab%2Fsignac-examples&type=Issues) to acquaint yourself with the project and our development process.

Note that the **signac** framework has a few separate repositories where issues are filed:

- [**signac**](https://github.com/glotzerlab/signac), core data management package
- [**signac-flow**](https://github.com/glotzerlab/signac-flow), workflow automation
- [**signac-dashboard**](https://github.com/glotzerlab/signac-dashboard), rapid data visualization in a browser
- [**signac-docs**](https://github.com/glotzerlab/signac-docs), the central documentation repository
- [**signac-examples**](https://github.com/glotzerlab/signac-examples), a set of example projects

# Projects

- [1. Developing a RESTful Interface for Data Managed with **signac**](https://github.com/glotzerlab/signac/wiki/GSoC-2022-Projects#1-developing-a-restful-interface-for-data-managed-with-signac)
- [2. Revising the signac-flow API](https://github.com/glotzerlab/signac/wiki/GSoC-2022-Projects#2-revising-the-signac-flow-api)

## 1. Developing a RESTful Interface for Data Managed with **signac**

**Difficulty:** Medium. **Time commitment:** 175 hours.

### Background

The core functionality of **signac** is the management of a database on the filesystem. The database is called a _project_, and the items in the database are called _jobs_. Metadata associated with a job is stored in the job _state point_ and _document_ JSON files, which are distributed throughout the database in subdirectories corresponding to each job. One of **signac**'s core features is the ability to interact with data and metadata through a Python API and a command-line interface (CLI). Users can perform standard database operations “create, read, update, delete” as well as execute search queries, import/export data, synchronize multiple projects, and create “views” using symbolic links.

### Goals and Outcomes

In this project, you will develop a new feature for the **signac** framework: a [REST API](https://en.wikipedia.org/wiki/Representational_state_transfer) that allows users to interface with a **signac** project through [HTTP requests like GET/PUT/POST/DELETE](https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol#Request_methods) in a similar way to the existing Python and CLI interfaces. There are 3 overarching goals for this project:

1. Develop an [Internationalized Resource Identifier (IRI)](https://en.wikipedia.org/wiki/Internationalized_Resource_Identifier) schema for representing core **signac** data structures like projects, jobs, state points, and search queries over the project. This will serve as the basis for the REST API endpoints. For previous discussions of this, see [#96](https://github.com/glotzerlab/signac/issues/96) and [#189](https://github.com/glotzerlab/signac/pull/189). The addition of IRIs will allow provenance tracking and stable cross-links between **signac** data structures, strengthening the framework’s core abilities to manage, track, and archive research data.
2. Using an industry standard Python API framework (such as [FastAPI](https://fastapi.tiangolo.com/)), implement, document, and test an application that can respond to requests for data from **signac** projects with data in a standard format, such as [JSON](https://en.wikipedia.org/wiki/JSON) (signac already uses JSON internally). This API will be documented with Sphinx and tested with pytest, like the existing Python and CLI interfaces.
3. Build an example client for the REST API that demonstrates its features. This can be simple, using a library like [requests](https://docs.python-requests.org/en/latest/), or a web-based application if time allows.

### Skills

- **Required:** Python 3 programming experience
- **Required:** Experience using `git` for version control (ideally with GitHub workflows like issues and pull requests)
- Preferred: Knowledge of JSON format
- Preferred: Knowledge of a package/tool/framework/library in any of the following fields (any programming language is acceptable - the links below list Python packages in those fields):
  - [databases](https://github.com/vinta/awesome-python#database) / [database drivers](https://github.com/vinta/awesome-python#database-drivers) / [ORM](https://github.com/vinta/awesome-python#orm)
  - [web frameworks](https://github.com/vinta/awesome-python#web-frameworks)
  - [RESTful APIs](https://github.com/vinta/awesome-python#restful-api)
  - [template engines](https://github.com/vinta/awesome-python#template-engine)
  - [testing](https://github.com/vinta/awesome-python#testing)

### Mentorship

See below.


## 2. Revising the signac-flow API

**Difficulty:** Medium. **Time commitment:** 175 hours.

### Background

The **signac-flow** workflow model is designed around the concept of _operations_ acting on jobs. It relies on **signac** to manage job data, allowing **signac-flow** to focus on workflow definition and execution. Recent expansions of this model have enabled _groups_ of multiple operations to act on jobs, as well as operations that can act on _aggregates_ of multiple jobs. Specific operation requirements (such as the required number of CPUs or GPUs to run on) are expressed using _directives_, while the execution graph itself (e.g. operation A must be completed before operation B) is expressed using _conditions_. All of these core concepts -- operations, groups, aggregates, directives, and conditions -- are defined using a convenient and expressive [decorator](https://docs.python.org/3/reference/compound_stmts.html#function-definitions)-based API. However, the expansion of the workflow model has exposed some limitations with this API, particularly with respect to the fragility of composing many decorators that each have their own set of options.

### Goals and Outcomes

In this project, you will enable users to define workflows leveraging the expressive and powerful features of the **signac-flow** framework with a more succinct and readable syntax. The three major goals of this project are:

1. Study the design constraints of the existing API. Some known issues and design flaws include: decorator ordering (discussed in [#600](https://github.com/glotzerlab/signac-flow/issues/600) and [#538](https://github.com/glotzerlab/signac-flow/issues/538)), limited ability to re-use operation decorator logic, problems in combining module-level decorators and Project-level decorators, inability to cache the results of condition functions ([#125](https://github.com/glotzerlab/signac-flow/issues/125)), and internal complexity with operator/group registration ([#237](https://github.com/glotzerlab/signac-flow/issues/237)).
2. Design a new API, which may be based on the existing proposals in [#600](https://github.com/glotzerlab/signac-flow/issues/600). The final API design will be developed with GSoC mentors and other members of the **signac** development team. The API should focus on addressing user needs such as reducing complexity for first-time users while continuing to enable the expressive and powerful features of the framework. The new API will be documented with [Sphinx](https://www.sphinx-doc.org/en/master/) and tested with [pytest](https://docs.pytest.org/en/stable/contents.html), like the existing features of the package.
3. Develop [Jupyter notebook](https://jupyter.org/) examples and updated tutorials to reflect the new API design.

### Skills

- **Required:** Python 3 programming experience
- **Required:** Experience using `git` for version control (ideally with GitHub workflows like issues and pull requests)
- Preferred: Knowledge of a package/tool/framework/library in any of the following fields (any programming language is acceptable - the links below list Python packages in those fields):
  - high-performance computing
  - [job schedulers](https://github.com/vinta/awesome-python#job-scheduler)
  - [parallel computing](https://github.com/vinta/awesome-python#concurrency-and-parallelism) or [distributed computing](https://github.com/vinta/awesome-python#distributed-computing)
  - [task queues](https://github.com/vinta/awesome-python#task-queues)
  - [template engines](https://github.com/vinta/awesome-python#template-engine)
  - [testing](https://github.com/vinta/awesome-python#testing)

### Mentorship

See below.

# Why work on **signac**?

* Learn to automate and scale computational workflows from laptops to [the world's largest supercomputers](https://signac.io/development/2018/12/05/summit-workshop.html)
* Improve your skills in designing user-centered APIs, working on collaborative teams, and using scientific Python
* Work on a project that will be used by scientific researchers at institutions around the globe
* Work with a friendly team!

# Mentorship

Our development team is distributed across several time zones, and we have an active [Slack workspace](https://signac.io/slack-invite), biweekly video calls, and biweekly development "sprints" to coordinate our efforts.

The following **signac** team members are interested in mentoring GSoC 2022 participants:

* Bradley Dice ([@bdice](http://github.com/bdice))
* Brandon Butler ([@b-butler](https://github.com/b-butler))
* Mike Henry ([@mikemhenry](https://github.com/mikemhenry))
* Hardik Ojha ([@kidrahahjo](https://github.com/kidrahahjo))
* Carl Simon Adorf ([@csadorf](https://github.com/csadorf))
* Vyas Ramasubramani ([@vyasr](http://github.com/vyasr))