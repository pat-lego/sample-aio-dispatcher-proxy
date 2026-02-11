# AEM Dispatcher + Adobe I/O Runtime Integration

This project demonstrates how to integrate Adobe Experience Manager (AEM) Dispatcher with Adobe I/O Runtime actions using a local proxy setup.

## Overview

The project consists of:
- **TinyProxy**: A lightweight HTTP/HTTPS proxy for routing requests
- **AEM Dispatcher**: Adobe's caching and security layer
- **Adobe I/O Runtime**: Serverless functions for backend logic
- **Sample Action**: A Node.js function that calls external APIs

## Architecture & Request Flow

The following diagram illustrates how a request flows through the system:

```mermaid
graph LR
    A[Customer Browser] -->|HTTP Request| B[AEM Dispatcher :8080]
    B -->|Proxy Request /aio| C[TinyProxy :8080]
    C -->|HTTPS| D[Adobe I/O Runtime]
    D -->|API Call| E[External Service/Mock API]
    E -->|Response| D
    D -->|Response| C
    C -->|Response| B
    B -->|Response| A
    
    style A fill:#e1f5ff
    style B fill:#ffe1e1
    style C fill:#fff4e1
    style D fill:#e1ffe1
    style E fill:#f0e1ff
```

### Flow Details:

1. **Customer Browser** → Makes an HTTP request to `http://localhost:8080/aio`
2. **AEM Dispatcher** (Apache) → Receives the request, applies routing rules from `aio.vhost`
3. **TinyProxy** → Acts as an HTTP/HTTPS proxy layer (`host.docker.internal:8080`)
4. **Adobe I/O Runtime** → Executes the serverless function (`aio/sample` action)
5. **External Service** → Your mock API endpoint (configured in `actions/sample/index.js`)
6. **Response flows back** through the same chain to the customer browser

**Key Components:**
- **Port 8080**: Used by both Dispatcher (external) and TinyProxy (proxy layer)
- **Virtual Host**: `dispatcher/aio.vhost` defines the `/aio` location routing
- **ProxyRemote**: All requests go through TinyProxy for HTTPS handling
- **ProxyPass**: Specific `/aio` paths are forwarded to Adobe I/O Runtime

## Prerequisites

- **macOS** (with Homebrew installed)
- **Docker Desktop** (version 2.2.0.5+ / Docker Engine v19.03.9+)
- **Node.js** (version 18 or higher)
- **Adobe Developer Console** account with access to create projects

## Installation & Setup

### 1. Install TinyProxy

Install TinyProxy using Homebrew:

```bash
brew install tinyproxy
```

### 2. Start TinyProxy

Run TinyProxy with the provided configuration file in debug mode:

```bash
tinyproxy -c tinyproxy.conf -d
```

This will start TinyProxy on port 8080, listening on localhost (127.0.0.1).

**Configuration details** (`tinyproxy.conf`):
- Port: 8080
- Listen: 127.0.0.1
- Allowed connections from: 127.0.0.1
- Connect ports: 80, 443

### 3. Create Adobe I/O Project

1. Navigate to [Adobe Developer Console](https://developer.adobe.com/console)
2. Click **"Create new project"**
3. Add **App Builder** to your project
4. Configure your workspace:
   - Add necessary APIs
   - Generate or upload credentials
   - Note your Namespace and credentials
5. Download the workspace configuration JSON file

### 4. Install Adobe I/O CLI

Install the Adobe I/O CLI globally:

```bash
npm install -g @adobe/aio-cli
```

Verify installation:

```bash
aio --version
```

For more information, visit the [Adobe I/O CLI GitHub repository](https://github.com/adobe/aio-cli).

### 5. Configure Adobe I/O CLI

Login and configure your workspace:

```bash
aio login
aio console:select-org
aio console:select-workspace
```

Alternatively, you can use the workspace configuration file you downloaded earlier.

### 6. Install Project Dependencies

Install the Node.js dependencies:

```bash
npm install
```

### 7. Set Up AEM Dispatcher

Follow the [AEM Dispatcher Tools setup guide](https://experienceleague.adobe.com/en/docs/experience-manager-learn/cloud-service/local-development-environment-set-up/dispatcher-tools) to configure the Dispatcher SDK.

#### Download and Extract Dispatcher Tools

1. Download the **AEM SDK** from Adobe Experience Cloud
2. Extract the Dispatcher Tools:

```bash
# On macOS/Linux
chmod a+x aem-sdk-dispatcher-tools-x.x.x-unix.sh
./aem-sdk-dispatcher-tools-x.x.x-unix.sh
```

#### Configure the Virtual Host

This project includes a custom virtual host configuration at `dispatcher/aio.vhost`.

**Key configuration details**:
- The vhost proxies requests through TinyProxy (`http://host.docker.internal:8080`)
- Requests to `/aio` are forwarded to your Adobe I/O Runtime action
- Update line 26-27 in `dispatcher/aio.vhost` with your workspace URL:

```apache
<Location /aio>
    ProxyPass "https://YOUR-NAMESPACE.adobeioruntime.net/api/v1/web/aio/sample" 
    ProxyPassReverse "https://YOUR-NAMESPACE.adobeioruntime.net/api/v1/web/aio/sample"
</Location>
```

#### Run Dispatcher Locally

Start the Dispatcher Docker container:

```bash
# Navigate to your Dispatcher SDK directory
cd /path/to/dispatcher-sdk-x.x.x

# Run Dispatcher with hot reload
./bin/docker_run_hot_reload.sh /path/to/this/project/dispatcher host.docker.internal:4502 8000
```

Replace `/path/to/this/project/dispatcher` with the full path to the `dispatcher` folder in this project.

### 8. Build and Deploy the App

Build your Adobe I/O Runtime actions:

```bash
aio app:build
```

Deploy your actions to Adobe I/O Runtime:

```bash
aio app:deploy
```

After successful deployment, you'll receive the URL(s) for your deployed action(s).

### 9. Configure Your Mock Endpoint

Edit the sample action to point to your mock API endpoint:

1. Open `actions/sample/index.js`
2. Update line 31 with your mock endpoint URL:

```javascript
const apiEndpoint = 'https://your-mock-api-endpoint.com/api'
```

3. Redeploy the action:

```bash
aio app:deploy
```

## Testing

Once everything is set up, you can test the integration:

1. Ensure TinyProxy is running
2. Ensure Dispatcher is running in Docker
3. Make a request through the Dispatcher:

```bash
curl http://localhost:8080/aio
```

This should route through:
1. Dispatcher (port 8080)
2. TinyProxy (proxy layer)
3. Adobe I/O Runtime (your deployed action)
4. Your mock API endpoint

## Project Structure

```
.
├── actions/
│   └── sample/
│       └── index.js          # Sample Adobe I/O Runtime action
├── dispatcher/
│   └── aio.vhost             # Apache virtual host configuration
├── tinyproxy.conf            # TinyProxy configuration
├── app.config.yaml           # Adobe I/O app configuration
└── package.json              # Node.js dependencies
```

## Development Workflow

1. **Modify your action**: Edit files in `actions/sample/index.js`
2. **Test locally**: Use `aio app:run` for local development
3. **Build**: Run `aio app:build`
4. **Deploy**: Run `aio app:deploy`
5. **Test**: Make requests through the Dispatcher

## Adobe I/O Runtime System Settings & Limitations

Understanding Adobe I/O Runtime's system settings and limitations is critical for designing and debugging your actions. Reference: [Adobe I/O Runtime System Settings](https://developer.adobe.com/app-builder/docs/guides/runtime_guides/system-settings)

### Key Limitations to Consider:

| Setting | Default | Range | Configurable |
|---------|---------|-------|--------------|
| **Timeout** | 60,000ms (1 min) for blocking calls | 100ms - 10,800,000ms (3 hours) | ✅ Per action |
| **Memory** | 256MB | 128MB - 4096MB | ✅ Per action |
| **Rate Limit (actions)** | 6000/minute | Up to 18,000/min | ⚠️ Via support ticket |
| **Code Size** | 22MB (with dependencies) | 0MB - 22MB | ❌ Fixed |
| **Payload Size** | 1MB | 0MB - 1MB | ❌ Fixed |
| **Result Size** | 1MB | 0MB - 1MB | ❌ Fixed |
| **Concurrent Executions** | 100 per namespace | 100 | ❌ Fixed |
| **Activation TTL** | 7 days | 7 days | ❌ Fixed |

### Important Considerations:

#### Timeout Settings
- **Blocking calls** (web actions): Maximum 60 seconds, regardless of timeout setting
- **Non-blocking calls**: Up to 3 hours (10,800,000ms)
- Actions exceeding 60 seconds should be invoked as non-blocking actions

To increase timeout (example: 5 minutes):
```bash
aio rt:action:create action-name source.js -t 300000
```

#### Pre-warmed Containers
Optimize for low-latency execution by using:
- Default Node version (Node.js 22 as configured in `app.config.yaml`)
- Memory settings: `256MB`, `512MB`, or `1024MB`

Pre-warmed containers significantly reduce cold start times.

#### Rate Limiting
- Standard actions: **6000 invocations per minute** per namespace
- Actions with extra logging (`X-OW-EXTRA-LOGGING: on`): **30 invocations per minute**
- Exceeding limits returns `429: TOO MANY REQUESTS`

#### Payload and Result Limits
- Maximum **1MB** for request payloads and action results
- If your action needs to process larger data, consider:
  - Using cloud storage (S3, Azure Blob) with presigned URLs
  - Chunking data into smaller requests
  - Streaming data through external services

#### Activation History
- Activations are retained for **7 days**
- Older activations won't appear in logs or history

### Best Practices for This Project:

1. **Keep actions lightweight**: The sample action fetches external data and returns JSON - ideal pattern
2. **Monitor timeout**: External API calls should complete within 60 seconds for web actions
3. **Handle errors gracefully**: Implement retry logic for external service failures
4. **Use appropriate memory**: Start with 256MB, scale up if needed based on actual usage
5. **Log efficiently**: Use structured logging for debugging without hitting the 10MB log limit

## Useful Commands

### Adobe I/O CLI

```bash
# Run app locally
aio app:run

# View logs
aio app:logs

# List deployed actions
aio runtime:action:list

# Get action details
aio runtime:action:get aio/sample
```

### TinyProxy

```bash
# Start in foreground (debug mode)
tinyproxy -c tinyproxy.conf -d

# Start as daemon
tinyproxy -c tinyproxy.conf
```

### Dispatcher

```bash
# Validate Dispatcher configuration
./bin/validate.sh /path/to/dispatcher/src

# View Dispatcher logs
docker logs -f <container-id>
```

## Troubleshooting

### TinyProxy not starting
- Check if port 8080 is already in use: `lsof -i :8080`
- Verify the configuration file path is correct

### Dispatcher can't connect to host.docker.internal
- Use your machine's local IP instead of `host.docker.internal`
- Find your IP: `ifconfig | grep inet`

### Adobe I/O action fails to deploy
- Verify you're logged in: `aio auth:list`
- Check your workspace selection: `aio console:where`
- Ensure your credentials are valid

### Proxy connection fails
- Verify TinyProxy is running
- Check that the proxy configuration in `dispatcher/aio.vhost` points to the correct host and port
- Ensure your Adobe I/O Runtime action URL is correct

## Resources

- [Adobe I/O Runtime Documentation](https://developer.adobe.com/runtime/docs/)
- [Adobe I/O CLI Documentation](https://github.com/adobe/aio-cli)
- [AEM Dispatcher Tools Setup Guide](https://experienceleague.adobe.com/en/docs/experience-manager-learn/cloud-service/local-development-environment-set-up/dispatcher-tools)
- [TinyProxy Documentation](https://tinyproxy.github.io/)

## License

Apache-2.0
