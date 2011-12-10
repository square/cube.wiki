A simple example of posting events to Cube using curl:

```bash
curl -X POST -d @events.json http://localhost:1080/1.0/event/put
```

Where `events.json` is a JSON file in the current working directory:

```javascript
[
  {
    "type": "random",
    "time": "2011-12-10T00:01:25.984Z",
    "data": {
      "random": 0.394306208533458
    }
  },
  {
    "type": "random",
    "time": "2011-12-10T00:01:27.344Z",
    "data": {
      "random": 0.44435356288269323
    }
  }
]
```