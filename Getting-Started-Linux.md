## Prerequisites
- [nodejs](https://nodejs.org/en/download/) >= 6.14

## Installation
```bash
wget https://github.com/CorpGlory/grafana-data-exporter/releases/download/0.5.0/grafana-data-exporter-0.5.0.tar.gz
tar -zxvf grafana-data-exporter-0.5.0.tar.gz
```

## Running
- Get a [Grafana API key](http://docs.grafana.org/http_api/auth/#create-api-token): `http://<your_grafana_url>/org/apikeys`, `viewer` role is enough.
- `cd grafana-data-exporter-0.5.0`
- Set your Grafana API key in `config.json` ([see example](https://github.com/CorpGlory/grafana-data-exporter/blob/master/config-example.json))
- run `node dist/server`

You can check the exporter status by visiting server host and port in browser (e.g. http://localhost:8000).