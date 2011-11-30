Assuming your collector is running on localhost port 1080. Edit your collectd.conf like so:

```apache
<Plugin write_http>
	<URL "http://localhost:1080/collectd">
		Format "JSON"
	</URL>
</Plugin>
```

Also, make sure you have `LoadPlugin write_http` enabled. You may also want to disable some of the other plugins with the default configuration, such as network.