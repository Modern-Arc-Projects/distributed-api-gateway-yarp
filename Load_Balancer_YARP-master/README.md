# Load Balancer YARP

A high-performance reverse proxy and load balancer built with **YARP** (Yet Another Reverse Proxy) on .NET 10. This project demonstrates load balancing with health checks, round-robin distribution, and failover capabilities across multiple backend web services.

## 📋 Project Overview

This solution consists of:

- **LoadBalancer_YARP**: The reverse proxy that routes incoming requests to backend services
- **WebAPI1, WebAPI2, WebAPI3**: Three identical backend web services running on different ports

The load balancer distributes traffic across all three backend services using a round-robin strategy and continuously monitors their health.

## 🏗️ Architecture

```
┌─────────────────────────────────┐
│   Client Requests               │
│   (e.g., localhost:7001)        │
└──────────────┬──────────────────┘
               │
               ▼
┌─────────────────────────────────┐
│   LoadBalancer_YARP             │
│   - YARP Reverse Proxy          │
│   - Health Checks (Active/Pass) │
│   - Round-Robin Load Balancing  │
└──────┬──────────────┬──────────┬─┘
       │              │          │
       ▼              ▼          ▼
┌────────────┐ ┌────────────┐ ┌────────────┐
│  WebAPI1   │ │  WebAPI2   │ │  WebAPI3   │
│  :5016     │ │  :5017     │ │  :5018     │
└────────────┘ └────────────┘ └────────────┘
```

## 🚀 Getting Started

### Prerequisites

- .NET 10 SDK or later
- Visual Studio 2022 or VS Code
- Windows/Linux/macOS

### Installation & Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com/DevPanchal297/Load_Balancer_YARP.git
   cd Load_Balancer
   ```

2. **Restore dependencies:**
   ```bash
   dotnet restore
   ```

3. **Run all services** (open multiple terminals):

   Terminal 1 - LoadBalancer:
   ```bash
   cd LoadBalancer_YARP
   dotnet run
   ```

   Terminal 2 - WebAPI1:
   ```bash
   cd WebAPI1
   dotnet run
   ```

   Terminal 3 - WebAPI2:
   ```bash
   cd WebAPI2
   dotnet run
   ```

   Terminal 4 - WebAPI3:
   ```bash
   cd WebAPI3
   dotnet run
   ```

### Port Configuration

| Service | Port |
|---------|------|
| LoadBalancer_YARP | 7001 (default) |
| WebAPI1 | 5016 |
| WebAPI2 | 5017 |
| WebAPI3 | 5018 |

## 📡 API Endpoints

### Health Check
- **Endpoint:** `GET /health`
- **Purpose:** Used by the load balancer to monitor backend service health
- **Response:** `200 OK - "Healthy"`

### Hello Endpoint
- **Endpoint:** `GET /Hello`
- **Purpose:** Returns a greeting from the specific backend service
- **Response Example:** 
  ```
  Hello From Server 1!
  ```
Each request cycles through WebAPI1 → WebAPI2 → WebAPI3 → WebAPI1... (round-robin)

## ⚙️ Configuration

### LoadBalancer Configuration (`appsettings.json`)

```json
{
  "ReverseProxy": {
    "Routes": {
      "route1": {
        "ClusterId": "cluster1",
        "Match": {
          "Path": "{**catch-all}"
        }
      }
    },
    "Clusters": {
      "cluster1": {
        "Destinations": {
          "destination1": { "Address": "http://localhost:5016" },
          "destination2": { "Address": "http://localhost:5017" },
          "destination3": { "Address": "http://localhost:5018" }
        },
        "LoadBalancingPolicy": "RoundRobin",
        "HealthCheck": {
          "Active": {
            "Enabled": "true",
            "Interval": "00:00:10",
            "Timeout": "00:00:10",
            "Policy": "ConsecutiveFailures",
            "Path": "/health"
          },
          "Passive": {
            "Enabled": true,
            "Policy": "TransportFailureRate",
            "ReactivationPeriod": "00:00:10"
          }
        }
      }
    }
  }
}
```

### Key Configuration Parameters

| Parameter | Description |
|-----------|-------------|
| `LoadBalancingPolicy` | `RoundRobin` - cycles through destinations evenly |
| `Active.Enabled` | Proactively checks health every 10 seconds |
| `Passive.Enabled` | Reacts to failures and marks unhealthy destinations |
| `HealthCheck.Path` | Endpoint to probe for health status |
| `ReactivationPeriod` | Time before retrying a failed destination |

## 🏥 Health Check System

### Active Health Checks
- **Interval:** Every 10 seconds
- **Timeout:** 10 seconds per check
- **Policy:** ConsecutiveFailures (fails after consecutive failures)
- **Path:** `/health` endpoint on each backend

### Passive Health Checks
- **Policy:** TransportFailureRate (tracks transport failures)
- **Reactivation Period:** 10 seconds before retrying failed destinations
- **Benefit:** Automatically removes unhealthy servers from rotation

### Testing Health Checks
```bash
# Test individual service health
curl http://localhost:5016/health
curl http://localhost:5017/health
curl http://localhost:5018/health
```

## 🔄 Load Balancing Features

### Round-Robin Distribution
Requests are distributed equally across all healthy destinations in sequence.

**Example traffic pattern:**
```
Request 1 → WebAPI1 (5016)
Request 2 → WebAPI2 (5017)
Request 3 → WebAPI3 (5018)
Request 4 → WebAPI1 (5016) [cycle repeats]
```

### Automatic Failover
If a service becomes unhealthy:
1. Active health checks detect the failure
2. The server is removed from the rotation
3. Traffic redirects to remaining healthy servers
4. Passive checks monitor for recovery
5. Once healthy, the server rejoins the pool

## 📊 Monitoring & Debugging

### Console Output
Each backend service logs when endpoints are called:
```
HelloController GET endpoint was called Of Server 1
```

### Health Check Logs
Monitor YARP's health check behavior in the console output of LoadBalancer_YARP.

## 🛠️ Technology Stack

- **Framework:** ASP.NET Core (.NET 10)
- **Reverse Proxy:** YARP (Yet Another Reverse Proxy) v2.3.0
- **Language:** C# 14.0
- **Build System:** .NET CLI

## 📦 Dependencies

```xml
<PackageReference Include="Yarp.ReverseProxy" Version="2.3.0" />
```

## 🔐 Security Considerations

- Currently allows all hosts (`"AllowedHosts": "*"`)
- Update firewall rules to restrict access as needed
- Consider implementing authentication/authorization
- Use HTTPS in production environments

## 📝 Project Structure

```
Load_Balancer/
├── LoadBalancer_YARP/
│   ├── Program.cs
│   ├── appsettings.json
│   └── LoadBalancer_YARP.csproj
├── WebAPI1/
│   ├── Controllers/
│   │   └── HelloController.cs
│   ├── Program.cs
│   ├── Properties/
│   │   └── launchSettings.json
│   └── WebAPI1.csproj
├── WebAPI2/
│   ├── Controllers/
│   │   └── HelloController.cs
│   ├── Program.cs
│   ├── Properties/
│   │   └── launchSettings.json
│   └── WebAPI2.csproj
├── WebAPI3/
│   ├── Controllers/
│   │   └── HelloController.cs
│   ├── Program.cs
│   ├── Properties/
│   │   └── launchSettings.json
│   └── WebAPI3.csproj
└── README.md
```

## 🚀 Advanced Usage

### Adding More Destinations
Edit `appsettings.json` to add additional backend services:
```json
"Destinations": {
  "destination1": { "Address": "http://localhost:5016" },
  "destination2": { "Address": "http://localhost:5017" },
  "destination3": { "Address": "http://localhost:5018" },
  "destination4": { "Address": "http://localhost:5019" }
}
```

### Changing Load Balancing Policy
Replace `"LoadBalancingPolicy": "RoundRobin"` with:
- `"Least Requests"` - directs to least busy server
- `"Random"` - random distribution
- `"PowerOfTwoChoices"` - compares two random servers

### Custom Routes
Create multiple routes for different paths:
```json
"Routes": {
  "api_route": {
    "ClusterId": "api_cluster",
    "Match": { "Path": "/api/{**catch-all}" }
  },
  "web_route": {
    "ClusterId": "web_cluster",
    "Match": { "Path": "/web/{**catch-all}" }
  }
}
```

## 📚 Resources

- [YARP Documentation](https://microsoft.github.io/reverse-proxy/)
- [ASP.NET Core Documentation](https://learn.microsoft.com/en-us/aspnet/core/)
- [Health Checks in ASP.NET Core](https://learn.microsoft.com/en-us/aspnet/core/host-and-deploy/health-checks)

## 👨‍💻 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 📧 Support

For issues, questions, or suggestions, please open an issue on the [GitHub repository](https://github.com/DevPanchal297/Load_Balancer_YARP).

---

**Created with ❤️ for learning and demonstrating .NET load balancing patterns**
