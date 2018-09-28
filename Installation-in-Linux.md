Prerequisites:
- [nodejs](https://nodejs.org/en/download/) >= 6.14

Steps:
- Install:
```bash
wget https://github.com/CorpGlory/grafana-data-exporter/releases/download/0.3.3/grafana-data-exporter-0.3.3.tar.gz
tar -zxvf grafana-data-exporter-0.3.3.tar.gz
cd grafana-data-exporter-0.3.3/
node dist/server
```

- Run:
1. `cd grafana-data-exporter`

2. Extract Grafana API key: (http://<your_grafana_url>/org/apikeys). API key role requires only Viewer access.

2. Create config file `api-keys.json` and input your Grafana API key in format:
```json
{
  "http://<GRAFANA_URL>": "<API_KEY>"
}
```

[See example](https://github.com/CorpGlory/grafana-data-exporter/blob/master/config-example.json)

> Note that you can use exporter with multiple Grafana instances.

3. `npm start`

You can check server status by visiting port 8000 in browser (e.g. http://localhost:8000).