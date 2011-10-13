Assuming your collector is running on localhost port 1080. Edit your collectd.conf like so:

```apache
<Plugin write_http>
	<URL "http://localhost:1080/collectd">
		Format "JSON"
	</URL>
</Plugin>
```
