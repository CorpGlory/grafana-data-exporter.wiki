# Linux
Currently it is only possible to run the exporter on `8000` port (will be fixed in https://github.com/CorpGlory/grafana-data-exporter/issues/14)
1. `cd grafana-data-exporter`

2. Extract Grafana API key: (http://<your_grafana_url>/org/apikeys). API key role requires only Viewer access.

2. Create config file `api-keys.json` and input your Grafana API key in format:
```json
{
  "http://<GRAFANA_URL>": "<API_KEY>"
}
```

[See example](https://github.com/CorpGlory/grafana-data-exporter/blob/master/api-keys-example.json)

> Note that you can use exporter with multiple Grafana instances.

3. `npm start`

You can check server status by visiting port 8000 in browser (e.g. http://localhost:8000).

# Docker

Running on `8000` port in Docker container.

Volumes:

- `/var/www/api-keys.json` (**required**, contains API keys for your Grafana hosts, see example)
- `/var/www/exported` (**optional**, directory which contains exported csv files and info about them)

Steps to run:
1. Download or build docker image
2. Create config file (see [example](https://github.com/CorpGlory/grafana-data-exporter/blob/master/api-keys-example.json))
3. Example of running Docker image on port `10000` with `api-keys.json` stored at `/home/exporter`:
```bash
docker run -d \
--restart always \
--name grafana-data-exporter \
-p 10000:8000 \
-v /home/exporter/exported:/var/www/exported \
-v /home/exporter/api-keys.json:/var/www/api-keys.json \
grafana-data-exporter
```


