## Adjust Logging Level

When running the container,</br>
You can adjust the log level by using the `LOG_LEVEL` environment variable:

```shell
docker run -d -p 8000:8000 -e LOG_LEVEL=DEBUG --name switcher_webapi tomerfi/switcher_webapi:latest
```

Allowed values are:
- `DEBUG`
- `INFO`
- `WARNING`
- `ERROR`
- `CRITICAL`

The default value if not set is `INFO`.