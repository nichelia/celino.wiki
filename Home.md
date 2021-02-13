Welcome to the celino wiki!

# Aim

The aim of this project, is to have a suite of (micro)services that will result in a better management over the Celery distributed system. Often, long tasks, nature of distributed system and any uncaught bugs / unexpected behaviours may result in confusion. We are here to solve just that.

# Dream

Still very early to have a perfect definition of what the Dream solution would look like, but as of today, this would be:

* Backend service: Establish connection to a Celery Broker to detect and emit celery worker events.
* Client service(s): Consume the backend service's messages (gRPC), POST requests to consumption services.
* Consumption services: A collection of services to persist and expose Workers/Tasks/Statuses data via REST API.
* Dashboard: Webapp that exposes the data from consumption services.
* Metrics: Prometheus celery exporter via connection to the backend service, offering a Grafana dashboard definition.

The above would result in:
* Ability to have real-time & persistent data of celery events.
* Ability to expose metrics to Prometheus / Grafana.
* 0 Overhead to the main celery application. this would only connect to the same broker, completely independent of your celery app (with one modification, enabling the events on celery workers `-E`).
* FrontEnd dashboard to demonstrate the real-time event nature.

# Overview of the architecture:

![Architecture Overview](https://raw.githubusercontent.com/nichelia/celino/main/diagram-service/bin/overview.png)