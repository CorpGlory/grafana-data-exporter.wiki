# Linux
Prerequisites:
- git
- [nodejs >= 6](https://nodejs.org/en/download/)

```bash
git clone https://github.com/CorpGlory/grafana-data-exporter.git
cd grafana-data-exporter
npm install
npm run build
npm start
```

# Docker
Prerequisites:
- git
- Docker

```bash
git clone https://github.com/CorpGlory/grafana-data-exporter.git
cd grafana-data-exporter
docker build -t grafana-data-exporter .
```