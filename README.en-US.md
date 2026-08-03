

# Short URL Generation Tool Based on Tencent Cloud EdgeOne Pages

#### One-Click Deploy to Tencent Cloud (Mainland China)
[![Deploy with EdgeOne Pages](https://cdnstatic.tencentcs.com/edgeone/pages/deploy.svg)](https://console.cloud.tencent.com/edgeone/pages/new?from=github&template=https://github.com/aihttp/eodwz)

#### One-Click Deploy to Tencent Cloud International (edgeone.ai)
[![Deploy with EdgeOne Pages](https://cdnstatic.tencentcs.com/edgeone/pages/deploy.svg)](https://edgeone.ai/pages/new?from=github&template=https://github.com/aihttp/eodwz)

A short URL redirect platform built using EdgeOne Pages Edge Functions


**Short Link Generation**: Supports custom or random short link identifiers;

**Access Statistics**: Real-time tracking of short link visits;

**Admin Interface**: Web interface to manage all short links


Supports flexible configuration of various environment variables: admin path, admin password, website analytics JS


## Project Features

- **Zero Static Files**: The entire frontend is a self-contained HTML document served directly from the function, requiring no separate frontend framework or build process
- **Dynamic Routing**: A single EdgeOne Function acts as a universal router:
- **Serverless Architecture**: Built on EdgeOne's global infrastructure to ensure low latency and high availability
- **Simple Deployment**: Requires minimal setup; just configure KV bindings and deploy the function


### Manual Deployment Steps

【Step 1】Fork this project to your repository. In the EdgeOne console: Create Project -> Import Project -> Framework Preset [Next] -> Fill in Environment Variables -> Start Deployment

```
## Environment variable configurations are all optional. If not configured, default values will be used.

ADMIN_PATH=admin

ADMIN_PASS=admin123456

ANALYTICS_CODE=<script src="https://tongji.test.cn/script.js" data-website-id="2f696503-af46-4820-bce6-3b7c1160f9d0"></script>

UMAMI_HOST=https://tongji.test.cn

UMAMI_WEBSITE_ID=2f696503-af46-4820-bce6-3b7c1160f9d0
```

【Step 2】In the project console -> KV Storage: Create a new namespace [any name], create a KV variable named [DWZ_KV] and bind it to this namespace

【Step 3】In the project console -> Build & Deployment -> Create New Deployment. Visit the default preview domain in your browser or bind your custom domain to view the result
  
### API Endpoints
- `POST /api/create` - Create a new short link
- `GET /api/links` - Retrieve a list of all short links
- `DELETE /api/delete` - Delete a specified short link
