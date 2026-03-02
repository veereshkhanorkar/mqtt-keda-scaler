# KEDA MQTT External Scaler

A custom external scaler for KEDA that scales Kubernetes deployments based on MQTT topic values.

## Features

- **Scales to 0**: When the MQTT topic value is 0, the deployment scales to 0 replicas
- **Scales up**: When the MQTT topic value is > 0, the deployment scales up
- **Real-time monitoring**: Subscribes to MQTT topics and reacts to value changes
- **Multiple topics**: Can monitor different topics for different ScaledObjects

## How It Works

The scaler:
1. Connects to your MQTT broker
2. Subscribes to the topic specified in the ScaledObject metadata
3. Stores the latest numeric value from the topic
4. When KEDA queries the scaler:
   - Returns `isActive: false` when value = 0 (deployment scales to 0)
   - Returns `isActive: true` when value > 0 (deployment scales up)
   - Returns the current value as the metric

## Prerequisites

- Kubernetes cluster with KEDA installed
- MQTT broker accessible from the cluster
- Docker (for building the image)
- Protocol Buffers compiler (`protoc`)

## Building

### 1. Generate gRPC Code from Proto

```bash
# Install protoc-gen-go if not already installed
go install google.golang.org/protobuf/cmd/protoc-gen-go@latest
go install google.golang.org/grpc/cmd/protoc-gen-go-grpc@latest

# Generate Go code from proto
mkdir -p externalscaler
protoc --go_out=. --go_opt=paths=source_relative \
    --go-grpc_out=. --go-grpc_opt=paths=source_relative \
    externalscaler.proto
```

### 2. Build the Docker Image

```bash
docker build -t mqtt-keda-scaler:latest .
```

If you're using a registry:
```bash
docker build -t your-registry/mqtt-keda-scaler:latest .
docker push your-registry/mqtt-keda-scaler:latest
```

## Deployment

### 1. Deploy the MQTT Scaler Service

First, update the `deployment.yaml` with your MQTT broker address:

```yaml
env:
- name: MQTT_BROKER
  value: "tcp://your-mqtt-broker:1883"
```

Then deploy:

```bash
kubectl apply -f deployment.yaml
```

This creates:
- A Deployment running the MQTT scaler
- A ClusterIP Service exposing the gRPC endpoint

### 2. Create a ScaledObject

Update `scaledobject.yaml` with:
- Your deployment name
- Your MQTT topic

```yaml
spec:
  scaleTargetRef:
    name: your-deployment-name  # Your app deployment
  triggers:
  - type: external
    metadata:
      scalerAddress: mqtt-keda-scaler.default.svc.cluster.local:9090
      topic: "your/mqtt/topic"  # Your MQTT topic
```

Deploy it:

```bash
kubectl apply -f scaledobject.yaml
```

## Configuration

### Environment Variables

The scaler supports these environment variables:

| Variable | Description | Default |
|----------|-------------|---------|
| `MQTT_BROKER` | MQTT broker URL (e.g., `tcp://broker:1883`) | `tcp://localhost:1883` |
| `GRPC_PORT` | gRPC server port | `:9090` |
| `MQTT_CLIENT_ID` | MQTT client ID | `keda-mqtt-scaler` |

### ScaledObject Metadata

| Parameter | Description | Required | Default |
|-----------|-------------|----------|---------|
| `scalerAddress` | Address of the scaler service | Yes | - |
| `topic` | MQTT topic to monitor | Yes | - |
| `targetValue` | Target value per replica | No | `1` |

## Usage Examples

### Example 1: Scale Based on Queue Depth

Publish queue depth to MQTT:
```bash
# Queue has 10 items
mosquitto_pub -h mqtt-broker -t "myapp/queue/depth" -m "10"

# Queue is empty
mosquitto_pub -h mqtt-broker -t "myapp/queue/depth" -m "0"
```

ScaledObject:
```yaml
triggers:
- type: external
  metadata:
    scalerAddress: mqtt-keda-scaler.default.svc.cluster.local:9090
    topic: "myapp/queue/depth"
    targetValue: "5"  # One pod per 5 items
```

### Example 2: Scale Based on Boolean Flag

Publish 1 (scale up) or 0 (scale down):
```bash
# Enable scaling
mosquitto_pub -h mqtt-broker -t "myapp/enabled" -m "1"

# Disable scaling (scale to 0)
mosquitto_pub -h mqtt-broker -t "myapp/enabled" -m "0"
```

ScaledObject:
```yaml
spec:
  minReplicaCount: 0
  maxReplicaCount: 3
  triggers:
  - type: external
    metadata:
      scalerAddress: mqtt-keda-scaler.default.svc.cluster.local:9090
      topic: "myapp/enabled"
```

## Testing

### 1. Check Scaler Logs

```bash
kubectl logs -l app=mqtt-keda-scaler -f
```

You should see:
```
Connected to MQTT broker: tcp://mqtt-broker:1883
MQTT External Scaler listening on :9090
```

### 2. Publish Test Messages

```bash
# Scale up
mosquitto_pub -h mqtt-broker -t "test/topic" -m "5"

# Scale to 0
mosquitto_pub -h mqtt-broker -t "test/topic" -m "0"
```

### 3. Check Scaling

```bash
kubectl get scaledobject mqtt-scaledobject
kubectl get hpa
kubectl describe hpa keda-hpa-mqtt-scaledobject
```

## Troubleshooting

### Scaler not connecting to MQTT

Check the logs:
```bash
kubectl logs -l app=mqtt-keda-scaler
```

Verify MQTT broker is accessible:
```bash
kubectl run -it --rm mqtt-test --image=eclipse-mosquitto --restart=Never -- \
  mosquitto_sub -h mqtt-broker -t test/topic -v
```

### ScaledObject shows errors

Check the ScaledObject status:
```bash
kubectl describe scaledobject mqtt-scaledobject
```

Common issues:
- `scalerAddress` incorrect - verify service name and namespace
- Topic not specified in metadata
- MQTT broker not reachable from scaler pod

### Deployment not scaling

1. Verify the scaler is receiving MQTT messages:
```bash
kubectl logs -l app=mqtt-keda-scaler | grep "Received value"
```

2. Check if KEDA is calling the scaler:
```bash
kubectl logs -l app=mqtt-keda-scaler | grep "IsActive called"
```

3. Verify HPA is created:
```bash
kubectl get hpa
```

## MQTT Authentication (Optional)

To add MQTT authentication, modify the scaler code to read credentials from environment variables:

```go
opts := mqtt.NewClientOptions()
opts.AddBroker(broker)
opts.SetClientID(clientID)

if username := os.Getenv("MQTT_USERNAME"); username != "" {
    opts.SetUsername(username)
}
if password := os.Getenv("MQTT_PASSWORD"); password != "" {
    opts.SetPassword(password)
}
```

Then update `deployment.yaml`:
```yaml
env:
- name: MQTT_USERNAME
  valueFrom:
    secretKeyRef:
      name: mqtt-credentials
      key: username
- name: MQTT_PASSWORD
  valueFrom:
    secretKeyRef:
      name: mqtt-credentials
      key: password
```

## Architecture

```
┌─────────────────┐
│   MQTT Broker   │
└────────┬────────┘
         │ (subscribe)
         │
    ┌────▼────────────────┐
    │  MQTT KEDA Scaler   │
    │  (External Scaler)  │
    └────────┬────────────┘
             │ gRPC
             │
        ┌────▼──────┐
        │   KEDA    │
        └────┬──────┘
             │
        ┌────▼──────┐
        │    HPA    │
        └────┬──────┘
             │
    ┌────────▼────────────┐
    │  Your Deployment    │
    └─────────────────────┘
```

## License

Apache 2.0 (following KEDA's license)

## Contributing

Contributions are welcome! Please ensure:
- Code follows Go best practices
- All functions are documented
- Test your changes with a real MQTT broker
- Update this README if adding features
# mqtt-keda-scaler
