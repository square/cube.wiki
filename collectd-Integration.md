Assuming your collector is running on localhost port 1080. Edit your collectd.conf like so:

```apache
<Plugin write_http>
	<URL "http://localhost:1080/collectd">
		Format "JSON"
	</URL>
</Plugin>
```

Also, make sure you have `LoadPlugin write_http` enabled. You may also want to disable some of the other plugins with the default configuration, such as network.

Some example queries (the exact syntax may depend on your host OS):

* median(collectd_load(shortterm).eq(host, "host.example.com"))
* median(collectd_memory(used).eq(host, "host.example.com"))
