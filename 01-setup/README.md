# 🚀 Angular Production & Development Setup - Complete Guide

> A comprehensive, production-ready Angular setup guide for enterprise applications

---

## 📋 Table of Contents

1. [System Requirements](#system-requirements)
2. [Installation Guide](#installation-guide)
3. [Project Configuration](#project-configuration)
4. [Development Environment Setup](#development-environment-setup)
5. [Production Environment Setup](#production-environment-setup)
6. [Complete File Structure](#complete-file-structure)
7. [Build Optimization](#build-optimization)
8. [Docker Configuration](#docker-configuration)
9. [CI/CD Pipeline Setup](#cicd-pipeline-setup)
10. [Security Configuration](#security-configuration)
11. [Performance Optimization](#performance-optimization)
12. [Monitoring & Logging](#monitoring--logging)
13. [Troubleshooting Guide](#troubleshooting-guide)
14. [Best Practices](#best-practices)

---

## 💻 System Requirements

### Minimum Requirements for Development

| Component | Version | Command to Check |
|-----------|---------|------------------|
| Node.js | v18.13.0+ | `node --version` |
| npm | v9.0.0+ | `npm --version` |
| Angular CLI | v17.0.0+ | `ng version` |
| Git | v2.30.0+ | `git --version` |
| RAM | 8GB+ | - |
| Disk Space | 5GB+ | - |

### Recommended Requirements for Production

| Component | Version | Notes |
|-----------|---------|-------|
| Node.js | v20.11.0 LTS | Latest LTS version |
| npm | v10.2.4+ | Latest stable |
| RAM | 16GB+ | For large builds |
| CPU | 4+ Cores | Faster compilation |
| Disk Space | 20GB+ | Including node_modules |

---

## 🔧 Installation Guide

### Step 1: Install Node.js & npm

#### Windows:
```powershell
# Download from: https://nodejs.org/
# Run installer as Administrator
# Verify installation:
node --version
npm --version
```

#### macOS:
```bash
# Using Homebrew
brew install node@20

# Or download from nodejs.org
# Verify:
node --version
npm --version
```

#### Linux (Ubuntu/Debian):
```bash
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt-get install -y nodejs
node --version
npm --version
```

### Step 2: Install Angular CLI

```bash
# Install globally
npm install -g @angular/cli

# Verify installation
ng version

# Expected output:
# Angular CLI: 17.2.0
# Node: 20.11.0
# Package Manager: npm 10.2.4
```

### Step 3: Create Production-Ready Angular Project

```bash
# Create project with all optimizations
ng new enterprise-app   --standalone   --routing   --style=scss   --ssr   --strict   --prefix=app

# Navigate to project
cd enterprise-app

# Install production dependencies
npm install --save-dev   @angular/material   @ngrx/store   @ngrx/effects   @ngrx/entity   @ngrx/store-devtools

# Install development tools
npm install --save-dev   @angular-eslint/builder   @angular-eslint/eslint-plugin   @angular-eslint/eslint-plugin-template   @angular-eslint/schematics   @angular-eslint/template-parser   eslint   prettier   husky   lint-staged
```

---

## ⚙️ Project Configuration

### 1. Enhanced `angular.json` - Production Ready

```json
{
  "$schema": "./node_modules/@angular/cli/lib/config/schema.json",
  "version": 1,
  "newProjectRoot": "projects",
  "projects": {
    "enterprise-app": {
      "projectType": "application",
      "schematics": {
        "@schematics/angular:component": {
          "changeDetection": "OnPush",
          "standalone": true,
          "style": "scss",
          "prefix": "app",
          "inlineTemplate": false,
          "inlineStyle": false,
          "skipTests": false,
          "flat": false
        },
        "@schematics/angular:service": {
          "providedIn": "root",
          "skipTests": false
        },
        "@schematics/angular:guard": {
          "functional": true
        }
      },
      "architect": {
        "build": {
          "builder": "@angular-devkit/build-angular:application",
          "options": {
            "outputPath": {
              "base": "dist/enterprise-app",
              "browser": "dist/enterprise-app/browser",
              "server": "dist/enterprise-app/server"
            },
            "index": "src/index.html",
            "browser": "src/main.ts",
            "server": "src/main.server.ts",
            "polyfills": ["zone.js"],
            "tsConfig": "tsconfig.app.json",
            "assets": [
              "src/favicon.ico",
              "src/assets",
              {
                "glob": "**/*",
                "input": "src/assets",
                "output": "/assets"
              }
            ],
            "styles": [
              "src/styles.scss",
              "node_modules/@angular/material/prebuilt-themes/indigo-pink.css"
            ],
            "scripts": [],
            "vendorChunk": true,
            "commonChunk": true,
            "extractCss": true,
            "sourceMap": {
              "scripts": true,
              "styles": true,
              "hidden": false,
              "vendor": false
            },
            "optimization": {
              "scripts": true,
              "styles": true,
              "fonts": true
            },
            "namedChunks": false,
            "aot": true,
            "extractLicenses": true,
            "buildOptimizer": true
          },
          "configurations": {
            "production": {
              "fileReplacements": [
                {
                  "src": "src/environments/environment.ts",
                  "replaceWith": "src/environments/environment.prod.ts"
                }
              ],
              "outputHashing": "all",
              "sourceMap": {
                "scripts": false,
                "styles": false,
                "hidden": false,
                "vendor": false
              },
              "optimization": {
                "scripts": true,
                "styles": true,
                "fonts": true
              },
              "budgets": [
                {
                  "type": "initial",
                  "maximumWarning": "500kB",
                  "maximumError": "1MB"
                },
                {
                  "type": "anyComponentStyle",
                  "maximumWarning": "4kB",
                  "maximumError": "8kB"
                },
                {
                  "type": "bundle",
                  "name": "main",
                  "maximumWarning": "200kB",
                  "maximumError": "300kB"
                },
                {
                  "type": "bundle",
                  "name": "polyfills",
                  "maximumWarning": "50kB",
                  "maximumError": "100kB"
                }
              ],
              "serviceWorker": true,
              "ngswConfigPath": "ngsw-config.json",
              "deleteOutputPath": true,
              "preserveSymlinks": false
            },
            "staging": {
              "fileReplacements": [
                {
                  "src": "src/environments/environment.ts",
                  "replaceWith": "src/environments/environment.staging.ts"
                }
              ],
              "optimization": false,
              "sourceMap": true,
              "namedChunks": true,
              "vendorChunk": true,
              "buildOptimizer": false,
              "outputHashing": "all"
            },
            "development": {
              "optimization": false,
              "sourceMap": true,
              "namedChunks": true,
              "vendorChunk": true,
              "buildOptimizer": false,
              "extractLicenses": false
            }
          },
          "defaultConfiguration": "development"
        },
        "serve": {
          "builder": "@angular-devkit/build-angular:dev-server",
          "configurations": {
            "production": {
              "buildTarget": "enterprise-app:build:production"
            },
            "staging": {
              "buildTarget": "enterprise-app:build:staging"
            },
            "development": {
              "buildTarget": "enterprise-app:build:development"
            }
          },
          "defaultConfiguration": "development",
          "options": {
            "port": 4200,
            "host": "localhost",
            "open": false,
            "liveReload": true,
            "hmr": false,
            "poll": 0,
            "ssl": false,
            "proxyConfig": "proxy.conf.json"
          }
        },
        "test": {
          "builder": "@angular-devkit/build-angular:karma",
          "options": {
            "main": "src/test.ts",
            "polyfills": ["zone.js", "zone.js/testing"],
            "tsConfig": "tsconfig.spec.json",
            "karmaConfig": "karma.conf.js",
            "assets": ["src/favicon.ico", "src/assets"],
            "styles": ["src/styles.scss"],
            "scripts": [],
            "codeCoverage": true,
            "coverageReporter": {
              "type": "lcov",
              "dir": "./coverage",
              "subdir": "."
            }
          }
        },
        "lint": {
          "builder": "@angular-eslint/builder:lint",
          "options": {
            "lintFilePatterns": [
              "src/**/*.ts",
              "src/**/*.html"
            ]
          }
        }
      }
    }
  },
  "cli": {
    "analytics": false,
    "cache": {
      "enabled": true,
      "environment": "all"
    },
    "schematicCollections": [
      "@angular-eslint/schematics"
    ]
  }
}
```

### 2. Environment Configuration Files

**`src/environments/environment.ts`** (Development)
```typescript
export const environment = {
  production: false,
  name: 'development',
  apiUrl: 'http://localhost:3000/api',
  apiVersion: 'v1',
  enableLogging: true,
  enableDebugTools: true,
  logLevel: 'debug',
  appVersion: '1.0.0-dev',
  features: {
    enableAnalytics: false,
    enableNotifications: true,
    enableChat: true,
    enableDarkMode: true
  },
  auth: {
    clientId: 'dev-client-id',
    authority: 'http://localhost:8080',
    redirectUri: 'http://localhost:4200',
    postLogoutRedirectUri: 'http://localhost:4200'
  },
  apiEndpoints: {
    users: '/users',
    products: '/products',
    orders: '/orders',
    auth: '/auth'
  },
  cacheConfig: {
    ttl: 300,
    maxSize: 100
  }
};
```

**`src/environments/environment.staging.ts`** (Staging)
```typescript
export const environment = {
  production: false,
  name: 'staging',
  apiUrl: 'https://staging-api.yourcompany.com/api',
  apiVersion: 'v1',
  enableLogging: true,
  enableDebugTools: false,
  logLevel: 'info',
  appVersion: '1.0.0-staging',
  features: {
    enableAnalytics: true,
    enableNotifications: true,
    enableChat: true,
    enableDarkMode: true
  },
  auth: {
    clientId: 'staging-client-id',
    authority: 'https://staging-auth.yourcompany.com',
    redirectUri: 'https://staging.yourcompany.com',
    postLogoutRedirectUri: 'https://staging.yourcompany.com'
  },
  apiEndpoints: {
    users: '/users',
    products: '/products',
    orders: '/orders',
    auth: '/auth'
  },
  cacheConfig: {
    ttl: 600,
    maxSize: 200
  }
};
```

**`src/environments/environment.prod.ts`** (Production)
```typescript
export const environment = {
  production: true,
  name: 'production',
  apiUrl: 'https://api.yourcompany.com/api',
  apiVersion: 'v1',
  enableLogging: false,
  enableDebugTools: false,
  logLevel: 'error',
  appVersion: '1.0.0',
  features: {
    enableAnalytics: true,
    enableNotifications: true,
    enableChat: true,
    enableDarkMode: true
  },
  auth: {
    clientId: 'prod-client-id',
    authority: 'https://auth.yourcompany.com',
    redirectUri: 'https://yourcompany.com',
    postLogoutRedirectUri: 'https://yourcompany.com'
  },
  apiEndpoints: {
    users: '/users',
    products: '/products',
    orders: '/orders',
    auth: '/auth'
  },
  cacheConfig: {
    ttl: 3600,
    maxSize: 500
  }
};
```

### 3. Package.json with Production Scripts

```json
{
  "name": "enterprise-angular-app",
  "version": "1.0.0",
  "private": true,
  "scripts": {
    "ng": "ng",
    "start": "ng serve --configuration=development",
    "start:staging": "ng serve --configuration=staging --port=4300",
    "start:prod": "ng serve --configuration=production --port=4400 --prod",
    "build": "ng build",
    "build:dev": "ng build --configuration=development",
    "build:staging": "ng build --configuration=staging",
    "build:prod": "ng build --configuration=production",
    "build:ssr": "ng build --configuration=production && ng run enterprise-app:server",
    "serve:ssr": "node dist/enterprise-app/server/server.mjs",
    "test": "ng test --code-coverage --watch=false",
    "test:watch": "ng test --code-coverage",
    "lint": "ng lint",
    "lint:fix": "ng lint --fix",
    "format": "prettier --write "src/**/*.{ts,html,scss,json}"",
    "format:check": "prettier --check "src/**/*.{ts,html,scss,json}"",
    "prepare": "husky install",
    "analyze": "ng build --stats-json && npx webpack-bundle-analyzer dist/enterprise-app/stats.json",
    "clean": "rimraf dist coverage .angular",
    "docker:build": "docker build -t enterprise-app .",
    "docker:run": "docker run -p 80:80 enterprise-app",
    "ci": "npm run lint && npm run test && npm run build:prod",
    "deploy:dev": "npm run build:dev && npx firebase deploy --only hosting:dev",
    "deploy:staging": "npm run build:staging && npx firebase deploy --only hosting:staging",
    "deploy:prod": "npm run build:prod && npx firebase deploy --only hosting:prod",
    "postinstall": "ngcc"
  },
  "dependencies": {
    "@angular/animations": "^17.0.0",
    "@angular/common": "^17.0.0",
    "@angular/compiler": "^17.0.0",
    "@angular/core": "^17.0.0",
    "@angular/forms": "^17.0.0",
    "@angular/platform-browser": "^17.0.0",
    "@angular/platform-browser-dynamic": "^17.0.0",
    "@angular/platform-server": "^17.0.0",
    "@angular/router": "^17.0.0",
    "@angular/service-worker": "^17.0.0",
    "@angular/ssr": "^17.0.0",
    "@ngrx/effects": "^17.0.0",
    "@ngrx/entity": "^17.0.0",
    "@ngrx/store": "^17.0.0",
    "@ngrx/store-devtools": "^17.0.0",
    "rxjs": "~7.8.0",
    "tslib": "^2.6.0",
    "zone.js": "~0.14.0",
    "@angular/material": "^17.0.0",
    "@angular/cdk": "^17.0.0",
    "express": "^4.18.0"
  },
  "devDependencies": {
    "@angular-devkit/build-angular": "^17.0.0",
    "@angular/cli": "^17.0.0",
    "@angular/compiler-cli": "^17.0.0",
    "@angular-eslint/builder": "^17.0.0",
    "@angular-eslint/eslint-plugin": "^17.0.0",
    "@angular-eslint/eslint-plugin-template": "^17.0.0",
    "@angular-eslint/schematics": "^17.0.0",
    "@angular-eslint/template-parser": "^17.0.0",
    "@types/express": "^4.17.0",
    "@types/jasmine": "~5.1.0",
    "@types/node": "^20.0.0",
    "@typescript-eslint/eslint-plugin": "^6.0.0",
    "@typescript-eslint/parser": "^6.0.0",
    "eslint": "^8.0.0",
    "husky": "^8.0.0",
    "jasmine-core": "~5.1.0",
    "karma": "~6.4.0",
    "karma-chrome-launcher": "~3.2.0",
    "karma-coverage": "~2.2.0",
    "karma-jasmine": "~5.1.0",
    "karma-jasmine-html-reporter": "~2.1.0",
    "lint-staged": "^15.0.0",
    "prettier": "^3.0.0",
    "rimraf": "^5.0.0",
    "typescript": "~5.2.0",
    "webpack-bundle-analyzer": "^4.10.0"
  },
  "lint-staged": {
    "*.{ts,html}": [
      "eslint --fix",
      "prettier --write"
    ],
    "*.scss": [
      "prettier --write"
    ]
  }
}
```

---

## 📁 Complete File Structure

```
enterprise-app/
│
├── .github/
│   └── workflows/
│       ├── ci.yml
│       └── cd.yml
│
├── .vscode/
│   ├── launch.json
│   ├── settings.json
│   ├── extensions.json
│   └── tasks.json
│
├── .husky/
│   ├── pre-commit
│   ├── pre-push
│   └── commit-msg
│
├── src/
│   ├── app/
│   │   ├── core/
│   │   │   ├── guards/
│   │   │   ├── interceptors/
│   │   │   ├── services/
│   │   │   └── constants/
│   │   ├── shared/
│   │   │   ├── components/
│   │   │   ├── directives/
│   │   │   ├── pipes/
│   │   │   └── models/
│   │   ├── features/
│   │   │   ├── auth/
│   │   │   ├── dashboard/
│   │   │   └── users/
│   │   ├── layouts/
│   │   ├── store/
│   │   ├── app.component.ts
│   │   ├── app.component.html
│   │   ├── app.component.scss
│   │   ├── app.config.ts
│   │   └── app.routes.ts
│   ├── assets/
│   ├── environments/
│   ├── styles/
│   ├── main.ts
│   ├── main.server.ts
│   ├── index.html
│   └── test.ts
│
├── .dockerignore
├── .editorconfig
├── .eslintrc.json
├── .gitignore
├── .prettierrc
├── angular.json
├── Dockerfile
├── docker-compose.yml
├── nginx.conf
├── package.json
├── proxy.conf.json
├── README.md
├── tsconfig.json
├── tsconfig.app.json
├── tsconfig.server.json
└── tsconfig.spec.json
```

---

## 🐳 Docker Configuration

### Dockerfile
```dockerfile
# Stage 1: Build
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY . .
RUN npm run build:prod

# Stage 2: Serve with Nginx
FROM nginx:alpine
COPY --from=builder /app/dist/enterprise-app/browser /usr/share/nginx/html
COPY nginx.conf /etc/nginx/nginx.conf
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

### docker-compose.yml
```yaml
version: '3.8'

services:
  app:
    build: .
    ports:
      - "80:80"
      - "443:443"
    environment:
      - NODE_ENV=production
      - API_URL=https://api.example.com
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost"]
      interval: 30s
      timeout: 10s
      retries: 3

  app-dev:
    build: 
      context: .
      target: builder
    command: npm start
    ports:
      - "4200:4200"
    volumes:
      - .:/app
      - /app/node_modules
    environment:
      - NODE_ENV=development

  nginx:
    image: nginx:alpine
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf
    ports:
      - "80:80"
    depends_on:
      - app
```

### nginx.conf
```nginx
server {
    listen 80;
    server_name yourdomain.com;
    root /usr/share/nginx/html;
    index index.html;

    gzip on;
    gzip_types text/plain text/css application/json application/javascript text/xml application/xml application/xml+rss text/javascript;

    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-XSS-Protection "1; mode=block" always;

    location / {
        try_files $uri $uri/ /index.html;
        expires 1h;
        add_header Cache-Control "public, no-transform";
    }

    location /api/ {
        proxy_pass https://backend-api.com/;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }

    location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }
}
```

---

## 🔄 CI/CD Pipeline (GitHub Actions)

### `.github/workflows/ci.yml`
```yaml
name: CI Pipeline

on:
  push:
    branches: [develop, main]
  pull_request:
    branches: [develop, main]

jobs:
  build:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        node-version: [18.x, 20.x]

    steps:
    - uses: actions/checkout@v3
    
    - name: Use Node.js ${{ matrix.node-version }}
      uses: actions/setup-node@v3
      with:
        node-version: ${{ matrix.node-version }}
        cache: 'npm'
    
    - name: Install dependencies
      run: npm ci
    
    - name: Lint
      run: npm run lint
    
    - name: Format check
      run: npm run format:check
    
    - name: Test
      run: npm run test
    
    - name: Build
      run: npm run build:prod
    
    - name: Upload artifacts
      uses: actions/upload-artifact@v3
      with:
        name: dist
        path: dist/
```

### `.github/workflows/cd.yml`
```yaml
name: CD Pipeline

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: production
    steps:
    - uses: actions/checkout@v3
    
    - name: Setup Node.js
      uses: actions/setup-node@v3
      with:
        node-version: '20.x'
    
    - name: Install dependencies
      run: npm ci
    
    - name: Build
      run: npm run build:prod
    
    - name: Docker build
      run: docker build -t enterprise-app:${{ github.sha }} .
    
    - name: Push to registry
      run: |
        docker tag enterprise-app:${{ github.sha }} ${{ secrets.REGISTRY }}/enterprise-app:latest
        docker push ${{ secrets.REGISTRY }}/enterprise-app:latest
    
    - name: Deploy to server
      uses: appleboy/ssh-action@v0.1.5
      with:
        host: ${{ secrets.DEPLOY_HOST }}
        username: ${{ secrets.DEPLOY_USER }}
        key: ${{ secrets.DEPLOY_KEY }}
        script: |
          docker pull ${{ secrets.REGISTRY }}/enterprise-app:latest
          docker stop enterprise-app || true
          docker rm enterprise-app || true
          docker run -d --name enterprise-app -p 80:80 ${{ secrets.REGISTRY }}/enterprise-app:latest
```

---

## 🔒 Security Configuration

### `.eslintrc.json`
```json
{
  "root": true,
  "ignorePatterns": ["projects/**/*"],
  "overrides": [
    {
      "files": ["*.ts"],
      "parserOptions": {
        "project": ["tsconfig.json"],
        "createDefaultProgram": true
      },
      "extends": [
        "plugin:@angular-eslint/recommended",
        "plugin:@angular-eslint/template/process-inline-templates"
      ],
      "rules": {
        "@angular-eslint/component-selector": [
          "error",
          {
            "prefix": "app",
            "style": "kebab-case",
            "type": "element"
          }
        ],
        "@angular-eslint/directive-selector": [
          "error",
          {
            "prefix": "app",
            "style": "camelCase",
            "type": "attribute"
          }
        ],
        "@typescript-eslint/no-explicit-any": "error",
        "@typescript-eslint/explicit-function-return-type": "warn",
        "@typescript-eslint/no-unused-vars": "error",
        "no-console": ["error", { "allow": ["warn", "error"] }]
      }
    },
    {
      "files": ["*.html"],
      "extends": ["plugin:@angular-eslint/template/recommended"],
      "rules": {
        "@angular-eslint/template/click-events-have-key-events": "error",
        "@angular-eslint/template/interactive-supports-focus": "error"
      }
    }
  ]
}
```

### `.prettierrc`
```json
{
  "semi": true,
  "singleQuote": true,
  "tabWidth": 2,
  "trailingComma": "es5",
  "printWidth": 100,
  "bracketSpacing": true,
  "arrowParens": "always",
  "endOfLine": "lf"
}
```

### `proxy.conf.json` (Development Proxy)
```json
{
  "/api": {
    "target": "http://localhost:3000",
    "secure": false,
    "logLevel": "debug",
    "changeOrigin": true,
    "pathRewrite": {
      "^/api": ""
    }
  },
  "/auth": {
    "target": "http://localhost:8080",
    "secure": false,
    "logLevel": "debug"
  }
}
```

---

## ⚡ Performance Optimization

### Build Optimization Commands

```bash
# Analyze bundle size
npm run analyze

# Production build with optimization
npm run build:prod

# Build with service worker
ng build --service-worker

# Build with source maps (for debugging prod)
ng build --source-map

# Build with budget warnings
ng build --verbose

# Build with maximum optimizations
ng build --prod --aot --build-optimizer --optimization
```

### Performance Budgets
```json
// In angular.json
"budgets": [
  { "type": "initial", "maximumWarning": "500kB", "maximumError": "1MB" },
  { "type": "anyComponentStyle", "maximumWarning": "4kB", "maximumError": "8kB" },
  { "type": "bundle", "name": "main", "maximumWarning": "200kB", "maximumError": "300kB" },
  { "type": "bundle", "name": "polyfills", "maximumWarning": "50kB", "maximumError": "100kB" },
  { "type": "bundle", "name": "vendor", "maximumWarning": "300kB", "maximumError": "500kB" }
]
```

---

## 📊 Monitoring & Logging

### Application Monitoring Setup

```typescript
// src/app/core/services/monitoring.service.ts
import { Injectable } from '@angular/core';
import { environment } from '../../../environments/environment';

@Injectable({ providedIn: 'root' })
export class MonitoringService {
  constructor() {
    if (environment.production) {
      this.initMonitoring();
    }
  }

  private initMonitoring(): void {
    // Add your monitoring tools
    // Example: Sentry, Google Analytics, etc.
  }

  logError(error: Error, context?: string): void {
    console.error(`[${context || 'App'}]:`, error);
    // Send to error tracking service
  }

  logInfo(message: string, data?: any): void {
    if (!environment.production || environment.enableLogging) {
      console.log(`[INFO]: ${message}`, data);
    }
  }
}
```

---

## 🚨 Troubleshooting Guide

### Common Issues & Solutions

| Issue | Error | Solution |
|-------|-------|----------|
| Build fails | `Memory limit exceeded` | Increase Node memory: `export NODE_OPTIONS="--max-old-space-size=4096"` |
| Port conflict | `Port 4200 already in use` | `ng serve --port 4300` or kill process |
| Module not found | `Cannot find module 'xyz'` | `npm install` or `npm ci` |
| Type errors | `TS2304: Cannot find name` | Update TypeScript: `npm update typescript` |
| Cache issues | Build not reflecting changes | `ng cache clean` or delete `.angular` folder |

### Debugging Commands

```bash
# Debug build process
ng build --verbose

# Debug tests
ng test --source-map --browsers=ChromeDebug

# Debug with inspector
node --inspect-brk node_modules/@angular/cli/bin/ng serve

# Check dependency tree
npm ls --depth=0

# Update dependencies safely
npm outdated
npm update
```

---

## ✅ Best Practices Checklist

### Development Best Practices
- [ ] Use standalone components
- [ ] Implement OnPush change detection
- [ ] Unsubscribe from observables
- [ ] Use trackBy in ngFor
- [ ] Lazy load feature modules
- [ ] Implement proper error handling
- [ ] Use environment variables
- [ ] Write unit tests for all services
- [ ] Use async pipe instead of manual subscription
- [ ] Implement route guards

### Production Best Practices
- [ ] Enable AOT compilation
- [ ] Enable build optimizer
- [ ] Enable service worker
- [ ] Set performance budgets
- [ ] Enable gzip compression
- [ ] Implement CDN for assets
- [ ] Use production API endpoints
- [ ] Disable debug tools
- [ ] Enable logging in production
- [ ] Implement monitoring

### Security Best Practices
- [ ] Sanitize user inputs
- [ ] Use HTTP interceptors for auth
- [ ] Implement CSRF protection
- [ ] Use Content Security Policy
- [ ] Enable HTTPS
- [ ] Store tokens securely
- [ ] Implement rate limiting
- [ ] Validate all API responses

---

## 📚 Additional Resources

| Resource | URL |
|----------|-----|
| Angular Official Docs | https://angular.dev |
| Angular CLI | https://angular.dev/cli |
| Angular Material | https://material.angular.io |
| NgRx Store | https://ngrx.io |
| Angular ESLint | https://github.com/angular-eslint/angular-eslint |

---

## ✅ Completion Checklist

- [ ] Node.js v20+ installed
- [ ] Angular CLI v17+ installed
- [ ] Production project created
- [ ] Angular.json configured
- [ ] Environment files created (dev, staging, prod)
- [ ] Docker configured
- [ ] CI/CD pipeline set up
- [ ] ESLint & Prettier configured
- [ ] Build optimization configured
- [ ] Performance budgets set
- [ ] Security headers configured
- [ ] Monitoring implemented
- [ ] Production build working
- [ ] Docker container working
- [ ] Deployment pipeline working

---

**🎉 Congratulations!** Your production-ready Angular setup is complete.

**Next Steps:**
- Set up authentication
- Configure state management
- Implement routing
- Add API integration

---

**📝 Version:** 1.0.0  
**📅 Last Updated:** 2024  
**👨‍💻 Maintained by:** Alagappan M (Development Team)
