> [Wiki](Home) ▸ **API Reference**

## [[Collector]]

The Collector is a server that runs (by default) on port 1080.

* [/1.0/event/put](Collector#wiki-event_put) - post events.
* [/collectd](Collector#wiki-collectd) - receive events from collectd.

## [[Evaluator]]

The Evaluator is a server that runs (by default) on port 1081.

* [/1.0/event/get](Evaluator#wiki-event_get) - query events.
* [/1.0/metric/get](Evaluator#wiki-metric_get) - query metrics.
* [/1.0/types/get](Evaluator#wiki-types_get) - query known event types.

## [[Events]]

Time-stamped events are how you get data into Cube.

* [event.type](Events) - a name for grouping related events (such as "request").
* [event.time](Events) - the event time in ISO 8601 format, UTC.
* [event.id](Events) - an optional unique identifier for replacing events.
* [event.data](Events) - an optional JSON blob for storing additional data with events.

## [[Metrics]]

Metrics are how you analyze events; group and reduce.

* [metric.time](Metrics) - the metric value time in ISO 8601 format, UTC.
* [metric.value](Metrics) - the computed metric value; may be undefined with missing data.
* [metric.id](Metrics) - optional; a unique identifier for multiplexing metric requests.

## [[Queries]]

* metric expression - an expression for computing metric values from grouped events.
* event expression - a subset of a metric expression for querying events.

## [[Storage]]

Cube stores events in MongoDB. You can access that data directly, if you like.

* events - a collection for storing events.
* metrics - a (typically capped) collection for caching computed metrics.

## [[Emitter]]

Cube provides a JavaScript WebSockets client for posting events to a collector.

* cube.emitter - construct a new emitter.
* emitter.open - connect to the Collector at the specified host and port.
* emitter.send - send a single event.
* emitter.close - close the connection, once all events have been sent.

## [[Meta]]

* cube_request - a built-in event that records requests sent to Cube's endpoints.
* cube_compute - a built-in event that records information about Cube's work computing metric.
