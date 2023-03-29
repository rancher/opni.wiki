# Release Checklist

## Monitoring

## Logging

## AIOps
* Within the Opni Admin Dashboard, go to the Log Anomaly and hit `install` button. That will setup the `opni-preprocessing service`, `opni-drain service`, `opni-opensearch-update-service` and the opni-inferencing-services for `control-plane`, `Rancher` and `Longhorn pods`. Check  that these 6 pods are running. The `opni-svc-drain` may have restarted a few times but that is expected behavior.

* Setup a downstream RKE2 cluster to ship logs over to the central Opni cluster.

* Verify that the preprocessing service is receiving logs by viewing the logs of the preprocessing services' pod. Additionally, check the logs of the control-plane inferencing service pod to ensure that control-plane logs are being properly received. Then, go into Opensearch Dashboards within the Opni UI plugin to verify that control plane log messages are being received and inferenced on.

* On the downstream RKE2 cluster, setup Longhorn as well. Check the logs of the Longhorn inferencing service pod to ensure that Longhorn logs are being properly received and also go into Opensearch Dashboards within the Opni plugin.

* On the downstream RKE2 cluster, setup Rancher as well. Check the logs of the Rancher inferencing service pod to ensure that Rancher logs are being properly received and also go into Opensearch Dashboards within the Opni plugin.

* On the central Opni cluster, configure a p2.xlarge GPU node. Once the node has been setup, run
`kubectl create -f https://raw.githubusercontent.com/NVIDIA/k8s-device-plugin/v0.13.0/nvidia-device-plugin.yml` to setup the NVIDIA daemon-set which will allow the GPU to be used for model training and inferencing.

* Setup the Boutique microservice on the central Opni cluster following this guide: https://github.com/rancher-sandbox/opni-demo-applications/tree/main/boutique

* Wait a few minutes for the logs from the Boutique to begin coming through to the central Opni cluster.

* Train a model on the `checkoutservice`, `paymentservice` and `redis-cart` deployments. Hit the `Upload Watchlist` button. 
<img width="781" alt="Screenshot 2023-03-29 at 4 23 35 PM" src="https://user-images.githubusercontent.com/8761010/228690026-0cefd096-6499-4a71-b131-5e009d2f2ff0.png">

* Verify that a banner appears at the top of the watchlist signifying the amount of time estimated for training the model.
<img width="725" alt="Screenshot 2023-03-29 at 4 24 43 PM" src="https://user-images.githubusercontent.com/8761010/228690117-556a1a11-839c-411a-8c39-d13cf0d54d29.png">

* Also, verify that the `opni-training-controller`, `opni-gpu-controller`, `opni-inference-service` and `opni-workload-drain` pods are now up and running.

* To simulate a fault, scale down the deployment of the `emailservice` to 0 replicas. Then, go into the Opensearch Dashboards page and within the Opni plugin, verify that you can see anomalous log messages within the `checkoutservice`

* Additionally, to test the logic that a model will not always be trained if the watchlist provided is a subset of the prior watchlist, remove the `redis-cart` deployment from the watchlist and hit `Update Watchlist`. Verify that a new model has not been trained as no new deployments were added to the watchlist.

* Hit the `Clear Watchlist` button that will clear any watchlist and reset the model. Verify within the `opni-gpu-controller` pod that the model has been reset by viewing the logs.





