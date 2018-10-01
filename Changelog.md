### [0.3.4] - 2018-10-01
#### Fixed
- Missing lodash lib in prod [#20](https://github.com/CorpGlory/grafana-data-exporter/issues/20)

### [0.3.3] - 2018-09-28
#### Added
- Integration with grafana-datasource-kit [#2](https://github.com/CorpGlory/grafana-data-exporter/issues/2)
  - InfluxDB support
  - Graphite support
  - Prometheus support
- Added task info [#13](https://github.com/CorpGlory/grafana-data-exporter/issues/13)
- Port to config [#14](https://github.com/CorpGlory/grafana-data-exporter/issues/14)

#### Changed
- Task-status JSON [#7](https://github.com/CorpGlory/grafana-data-exporter/issues/7)

#### Fixed
- Check for exported directory [#6](https://github.com/CorpGlory/grafana-data-exporter/issues/6)
- Progress > 100% [#11](https://github.com/CorpGlory/grafana-data-exporter/issues/11)

### [0.3.1] - 2018-05-14
#### Added
- Show confirmation modal on task delete.

### [0.3.0] - 2018-05-10
#### Added
- Save user that initialized export.
- Support different grafana URLs.
- Delete tasks.

### [0.2.0] - 2018-05-09
#### Added
- Fetch data from Grafana API and save it to CSV.
- Endpoint for showing task status in Simple-JSON datasource format.
- CSV download URL on task finish.