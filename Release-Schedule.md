Opni is an observability tool that comes with the following:
* Multi Cluster Logging
* Multi Cluster Monitoring
* AIOPs
* Alerting

## Releases
#### v0.7.0 (November 23, 2022)
Introduction of Opni Alerting

### v0.8 (December 16, 2022)
Introduction of Opni AI workload training module:
* Pre-req: NVIDIA GPU is enabled in cluster Opni is installed in
* Users can select deployments are important to them in the Opni Admin UI -> a model will be trained for the user and logs belonging to those deployments in the future will be given a "Normal" or "Anomalous" label
* Users can ingest these insights in the Opni plugin in their Opensearch Dashboards (enabled when Opni Logging backend is setup)