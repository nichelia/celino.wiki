Eligible (micro)service:
* small footprint (both codebase, dependencies wise).
  * Limited number of files, functions, lines of code.
* Backend exposed only via API.
* Third-party connections to be isolated (e.g. dedicated database for each service).
* Offer logging as console (`stdout`, `stderr`).
* Offer monitoring with an API endpoint that returns prometheus structured data.

Considerations:
1. Data to be driven by celery/broker backends.
2. Ability to start, stop, kill, list, query workers/tasks.

Tech Stack:

| Tech Stack ||
| --- | ---|
| Programming Languages | [Python](https://www.python.org/), [Angular](https://angular.io) |
| Package/Dependency Manager | [Poetry](https://python-poetry.org/) |
| Webserver | [FastAPI](https://fastapi.tiangolo.com/) |
| ASGI server | [Uvicorn](http://www.uvicorn.org/) |
| Persistence / Database | [PostgreSQL](https://www.postgresql.org/) |
| Development Environment | [Docker](https://www.docker.com/) |
| Testing Environment | [Docker](https://www.docker.com/) |
| Production Environment | [Kubernetes](https://kubernetes.io/) |
| Monitoring | [Prometheus](https://prometheus.io/) / [Grafana](https://grafana.com/) with metrics endpoint |
| Logging | [ELKStack](https://www.elastic.co/) with console logging |
