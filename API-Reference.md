> [Wiki](Home) ▸ **API Reference**

## [[Collector]]

Collectors receive events from emitters and save them to Cube's Mongo database.

* [/1.0/event/put](Collector#wiki-event_put) - send events, either as HTTP POST or WebSockets.
* [udp](Collector#wiki-udp) - send events via UDP.
* [/collectd](Collector#wiki-collectd) - sends events from collectd.

## [[Evaluator]]

Evaluators compute metrics and stream events to clients.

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

The evaluator supports two different types of queries for finding events and computing metrics.

* [metric expression](Queries) - an expression for computing metric values from grouped events.
* [event expression](Queries) - a subset of a metric expression for querying events.

## [[Emitter]]

Cube provides a JavaScript WebSockets client for posting events to a collector.

* [cube.emitter](Emitter) - construct a new emitter.
* [emitter.open](Emitter) - connect to the Collector at the specified host and port.
* [emitter.send](Emitter) - send a single event.
* [emitter.close](Emitter) - close the connection, once all events have been sent.

## [[Meta]]

* [cube_request](Meta) - a built-in event that records requests sent to Cube's endpoints.
* [cube_compute](Meta) - a built-in event that records information about Cube's work computing metric.