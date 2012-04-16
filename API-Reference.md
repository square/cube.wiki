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

* event.type - the event type (such as "request"); typically singular, of the form /[a-z\_][a-zA-Z0-9\_]*/.
* event.time - the event time in ISO 8601 format, UTC.
* event.data - optional; additional event data to store.
* event.id - optional; a unique identifier for the event, so it can be updated later.
* cube_request - a built-in event that records requests sent to Cube's endpoints.
* cube_compute - a built-in event that records information about Cube's work computing metric.

## [[Metrics]]

* value.time - the metric value time in ISO 8601 format, UTC.
* value.value - the computed metric value; may be undefined with missing data.
* value.id - optional; a unique identifier for multiplexing metric requests.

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