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

## Discover Devices with Docker

You can use [aioswitcher's discover_devices script](https://github.com/TomerFi/aioswitcher/blob/dev/scripts/discover_devices.py).</br>
You just need [Python](https://www.python.org/) and the [aioswitcher](https://pypi.org/project/aioswitcher/) module installed.

If you want to skip these steps, you can run the script using docker.</br>
- Clone or download the zip archive of [aioswitcher](https://github.com/TomerFi/aioswitcher).
- Step into the `aioswitcher` folder and execute:
  ```shell
  docker run --rm -it -p 20002:20002/udp -v ${PWD}/scripts:/usr/src/scripts -w /usr/src/scripts  python  /bin/bash -c "pip install aioswitcher && python discover_devices.py 20"
  ```

** Modify the `20` value to the total number of seconds you need the discovery to listen for devices.

> Please Note: The device and the station executing the script should be on the same network with no firewall restriction between them.

## Supported Hardware

| OS    | Arch    | Base Image                |
| ----- | ------- | ------------------------- |
| Linux | amd64   | [python:3.9-slim][0]      |
| Linux | arm32v7 | [arm32v7/python:3.9.6][1] |

[0]: https://hub.docker.com/layers/python/library/python/3.9.6-slim/images/sha256-ec7a755e6313da2f7db02d8e82f6b0813b176f06c5622174c8ab45feefc8096d?context=explore
[1]: https://hub.docker.com/layers/arm32v7/python/3.9.6/images/sha256-f64a863c7fb7d966124982285a3f98f84db0a4f627501ac78d88fa96a4e55e3a?context=explore