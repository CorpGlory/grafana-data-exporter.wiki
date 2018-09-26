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
