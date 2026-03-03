# Tracing


# Install Istio
~~~bash
helm dependency build ./3_istio
helm install istio ./3_istio -n istio-system --create-namespace
kubectl label ns prometheus istio-injection=enabled
kubectl rollout restart deploy,sts,ds -n prometheus
~~~
