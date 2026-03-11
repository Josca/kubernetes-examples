# Tracing

# Deploy Traefik
~~~bash
helm upgrade --install traefik ./traefik -n traefik --create-namespace
~~~

# Install tempo
~~~bash
helm upgrade --install tempo ./tempo -n tracing --create-namespace
~~~

# Deploy Otel
~~~bash
helm upgrade --install otel ./otel -n tracing
~~~

# Install Istio
~~~bash
helm upgrade --install istio ./istio -n istio-system --create-namespace
~~~

# Create create custom objeacts
- Namespace `prometheus` with Istio label
- Istio `Telemetry` object to setup tracing using Otel.
~~~bash
helm upgrade --install raw ./raw -n raw --create-namespace
~~~

# Deploy kube-prometheus-stack to Prometheus namespace
~~~bash
helm upgrade --install prometheus ./prometheus  -n prometheus
~~~

# Get Grafana password
~~~bash
kubectl get secret prometheus-grafana -n prometheus -o jsonpath="{.data.admin-password}" | base64 -d; echo
~~~

Use `admin` username and the password to login.
