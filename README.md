
# NetworkPulse — Network Monitoring, Intelligence & Management Platform

<p align="center">
  <strong>A modular network-management application bringing device administration, network topology, performance monitoring, security insights and AI-assisted support into one workspace.</strong>
</p>

<p align="center">
  <a href="https://opeyeminid.netlify.app/">
    <img src="https://img.shields.io/badge/LIVE%20APPLICATION-Visit%20Demo-16A34A?style=for-the-badge&logo=netlify&logoColor=white" alt="Live Application" />
  </a>
  <a href="https://github.com/FaymusMike/NetworkPulse">
    <img src="https://img.shields.io/badge/GITHUB-View%20Repository-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub Repository" />
  </a>
</p>

<p align="center">
  <a href="https://github.com/FaymusMike">
    <img src="https://img.shields.io/badge/DEVELOPER-FaymusMike-181717?style=for-the-badge&logo=github&logoColor=white" alt="Developer GitHub Profile" />
  </a>
  <a href="https://www.linkedin.com/in/michael-adedeji-fayoyiwa/">
    <img src="https://img.shields.io/badge/LINKEDIN-Michael%20Adedeji%20Fayoyiwa-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="Developer LinkedIn Profile" />
  </a>
  <a href="mailto:fayosmichael@gmail.com">
    <img src="https://img.shields.io/badge/EMAIL-Contact%20Developer-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Developer Email" />
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/JavaScript-ES%20Modules-F7DF1E?style=flat-square&logo=javascript&logoColor=black" />
  <img src="https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black" />
  <img src="https://img.shields.io/badge/D3.js-F9A03C?style=flat-square&logo=d3dotjs&logoColor=white" />
  <img src="https://img.shields.io/badge/Chart.js-FF6384?style=flat-square&logo=chartdotjs&logoColor=white" />
  <img src="https://img.shields.io/badge/Netlify-00C7B7?style=flat-square&logo=netlify&logoColor=white" />
  <img src="https://img.shields.io/badge/PWA-5A0FC8?style=flat-square&logo=pwa&logoColor=white" />
</p>

---

## 1. Project Overview

NetworkPulse is a modular web application concept for network administration, infrastructure visibility and security-oriented monitoring.

It brings several network-management activities into a unified workspace, allowing users to navigate between device administration, network topology, monitoring charts, network intelligence, security checks, reporting and an AI-assisted network support interface.

The project is built around a component-oriented JavaScript architecture. Each major application area has a dedicated module, while shared authentication, Firebase configuration, API clients and offline utilities support the wider application.

NetworkPulse explores the integration of network-management workflows with modern browser technologies and cloud-connected application services.

## 2. The Problem It Addresses

Network administrators often work with different tools to maintain device inventories, understand network structure, review performance information and investigate potential security concerns.

NetworkPulse explores how these activities can be brought together through a single administrative interface.

The project is designed around five practical objectives:

1. Provide a central view of network infrastructure.
2. Organise network-device records and relationships.
3. Present performance indicators through visual monitoring tools.
4. Provide quick access to network-intelligence and security checks.
5. Support reporting and AI-assisted technical guidance.

## 3. Major Application Modules

### 3.1 Authentication and User Access

NetworkPulse includes a Firebase Authentication integration.

The authentication interface provides:

- Email and password login.
- Account registration.
- Google sign-in.
- Logout.
- Authentication-state monitoring.
- User profile creation and retrieval.
- User-role selection during registration.

The application includes role labels such as Viewer, Network Engineer and Admin.

The current implementation provides the authentication and profile foundation. Production-grade role enforcement and authorisation must be verified and completed through trusted backend and Firebase security rules.

### 3.2 Network Operations Dashboard

The dashboard is the central overview of the application.

It brings together network-related indicators through dedicated widgets.

The dashboard includes:

- Active-device summary.
- Network-health score.
- Traffic overview chart.
- Active-alert display.
- Connection-status indicator.
- Notification counter.

The dashboard uses Firebase data queries for device and alert information, and includes cached-data handling for offline situations.

The traffic chart and some live-looking dashboard updates are simulated in the current implementation. They should not be interpreted as direct measurements from physical routers, switches or monitoring agents.

### 3.3 Device Management

Device management is one of the main data-oriented modules.

The device manager contains Firebase Firestore operations for retrieving, creating, updating and deleting device records.

The module supports workflows for:

- Adding network devices.
- Viewing device information.
- Editing device details.
- Deleting device records.
- Loading device records from Firestore.
- Displaying device information in a management table.
- Handling device updates.
- Caching device information for offline access.
- Loading additional device records.
- Uploading and processing device configuration files through the application workflow.

The application is organised around common network-device categories, including:

- Routers.
- Switches.
- Firewalls.
- Servers.
- Client devices.

Device information can include names, device types, IP addresses, status and network-related configuration fields.

The source also includes drag-and-drop interactions around the device table and device-configuration upload handling.

### 3.4 Interactive Network Topology

NetworkPulse includes a dedicated topology module built with D3.js.

This module is designed to represent network infrastructure visually through nodes and connections.

Its implementation includes:

- Retrieving device records from Firestore.
- Retrieving connection records from Firestore.
- Building topology nodes.
- Building network links.
- Rendering an SVG-based visualisation.
- D3 force simulation.
- Drag interactions for repositioning nodes.
- Saving node positions back to device records.
- Updating the topology when connected data changes.
- Handling browser resizing.

This provides a visual representation of how network components relate to one another.

The topology view is intended to make network structure easier to understand than a plain device inventory.

### 3.5 Network Performance Monitoring

The monitoring module provides three principal chart categories:

| Metric | Description |
|---|---|
| Bandwidth | Network bandwidth usage |
| Latency | Network response delay |
| Packet Loss | Percentage of packets lost |

Chart.js is used to display the monitoring information.

The source includes:

- Historical metric retrieval.
- Realtime Database integration.
- Periodic metric updates.
- Chart refresh operations.
- Monitoring alert generation.
- Network-health calculation.
- Storage of monitoring information.

The application includes threshold-oriented anomaly checks for high bandwidth, latency and packet loss.

These conditions can produce alert notifications and update the network-health status.

**Important:** The current metric-generation function uses random values rather than collecting telemetry directly from physical network equipment. The charts therefore demonstrate the monitoring workflow and should be treated as simulated monitoring data until connected to real network telemetry.

### 3.6 Network Intelligence

The Network Intelligence module provides interfaces for investigating network and domain information.

It includes three main lookup tools:

**IP Geolocation**

Users can enter an IP address to request geolocation information, including:

- City.
- Region.
- Country.
- Coordinates.
- Organisation or ISP.
- Timezone, where returned by the provider.

The API-client layer includes an IPInfo integration and a demonstration-data fallback.

**DNS Lookup**

The DNS lookup tool accepts a domain name and queries Google's DNS-over-HTTPS resolver.

It presents resolved IP addresses and provides a workflow for checking returned addresses through the security tools.

**WHOIS Lookup**

The WHOIS interface allows users to submit a domain or IP-related lookup request through the configured WHOIS API client.

These tools bring basic network intelligence workflows into the application rather than requiring users to navigate between several independent interfaces.

### 3.7 Security Insights

The Security Insights module provides a collection of security-oriented checks.

#### Password Security Analysis

The application includes a password-strength assessment that examines characteristics such as:

- Password length.
- Uppercase characters.
- Lowercase characters.
- Numeric characters.
- Special characters.
- Common password patterns.

The source also includes a SHA-1 hashing function and a Have I Been Pwned range-query integration for checking whether a password hash appears in known breach data.

The implementation uses the range-query approach rather than needing to send the complete password to the breach-checking service.

The result interface presents a strength label, score and recommendations.

This is a lightweight password assessment, not a substitute for a dedicated enterprise password-auditing system.

#### IP Threat Intelligence

The IP threat-checking workflow uses the AbuseIPDB API client when configured.

It presents information such as:

- Abuse confidence score.
- Total reports.
- Last reported date.
- Country code.
- ISP information.

The application can present a risk-oriented result based on the returned confidence score.

If the provider is unavailable or the required API credentials are not configured, the API client can return demonstration data. Such results must not be interpreted as verified threat intelligence.

#### DNS Resolution Checker

The security interface also provides a DNS-resolution workflow that retrieves IP addresses for a supplied domain and allows users to continue with an IP threat check.

#### Geo-IP Tracking

The Geo-IP tool provides a separate interface for checking an IP address's approximate geographic and network information.

#### Security Event Logging

The security module contains Firestore operations for recording security-related events, including password checks, IP threat checks and Geo-IP activity.

This provides a starting point for a central security-event history.

### 3.8 AI Network Assistant

NetworkPulse includes an AI-assisted network support interface called NetWise.

The assistant is designed to help users explore network-management topics such as:

- Network topology.
- Device configuration.
- Troubleshooting.
- Network security.
- Performance optimisation.
- VLAN and subnet planning.
- Firewall configuration concepts.

The application contains an OpenRouter chat-completions integration and maintains a limited conversation history for contextual responses.

When the external AI service is not configured or an API request fails, the assistant falls back to predefined demonstration responses.

The assistant should therefore be described as an AI integration with a demonstration fallback, not as an always-available live AI service.

### 3.9 Network Reports and PDF Generation

The reporting module combines device information, monitoring summaries and topology information into a report-oriented view.

The report preview includes:

- Report generation date.
- User information.
- Total device count.
- Active-device count.
- Network-health summary.
- Device inventory.
- Average bandwidth.
- Average latency.
- Average packet loss.
- Topology node count.
- Topology connection count.

The application also includes PDF report generation using jsPDF.

The generated report is designed to provide a printable summary of network infrastructure and performance information.

### 3.10 Offline Support and Data Synchronisation

NetworkPulse includes a dedicated offline-sync utility and service-worker implementation.

The offline utility provides:

- Local caching of selected application data.
- Cache validity checks.
- Offline-state handling.
- Storage of selected device information.
- Storage of monitoring data.
- Synchronisation attempts when connectivity returns.

The service worker provides application-resource caching and cache-management logic.

This provides a foundation for improving application availability during temporary network interruptions.

Offline synchronisation should be treated as an implementation foundation rather than a guarantee that every application operation is available offline.

## 4. System Architecture

```mermaid
flowchart TB
    A["NetworkPulse Web Application"] --> B["Authentication"]
    A --> C["Dashboard"]
    A --> D["Device Management"]
    A --> E["Network Topology"]
    A --> F["Performance Monitoring"]
    A --> G["Network Intelligence"]
    A --> H["Security Insights"]
    A --> I["AI Assistant"]
    A --> J["Reports"]

    B --> K["Firebase Authentication"]
    D --> L["Cloud Firestore"]
    E --> L
    F --> M["Firebase Realtime Database"]
    H --> L

    G --> N["IPInfo / DNS / WHOIS"]
    H --> O["AbuseIPDB / Password Breach Check"]
    I --> P["OpenRouter API or Demo Mode"]

    A --> Q["Service Worker and Offline Cache"]
    Q --> R["LocalStorage Cache"]
```

## 5. Technology Stack

| Technology | Purpose |
|---|---|
| HTML5 | Main application structure |
| CSS3 | Custom interface styling |
| Bootstrap 5 | Layout and responsive components |
| Font Awesome | Interface icons |
| Inter | Application typography |
| JavaScript ES Modules | Modular application architecture |
| Firebase Authentication | Email/password and Google authentication |
| Cloud Firestore | User, device, alert and application records |
| Firebase Realtime Database | Network status and monitoring data |
| D3.js | Interactive network topology |
| Chart.js | Monitoring and analytics charts |
| OpenRouter | AI assistant integration |
| IPInfo | IP geolocation integration |
| AbuseIPDB | IP reputation integration |
| Google DNS-over-HTTPS | DNS lookup |
| Have I Been Pwned API | Password breach-range checking |
| WHOIS API | Domain information lookup |
| jsPDF | PDF report generation |
| Service Workers | Application caching and offline support |
| Netlify | Hosting and deployment |

## 6. Repository Structure

```text
NetworkPulse/
│
├── index.html
├── package.json
├── netlify-build.js
├── sw.js
│
├── css/
│   ├── style.css
│   └── dark-mode.css
│
├── js/
│   ├── app.js
│   │
│   ├── auth/
│   │   └── auth.js
│   │
│   ├── components/
│   │   ├── ai-assistant.js
│   │   ├── dashboard.js
│   │   ├── device-manager.js
│   │   ├── monitoring.js
│   │   ├── network-intel.js
│   │   ├── reports.js
│   │   ├── security-insights.js
│   │   └── topology.js
│   │
│   ├── config/
│   │   ├── api-keys.js
│   │   ├── env-config.template.js
│   │   └── firebase-config.js
│   │
│   └── utils/
│       ├── api-clients.js
│       └── offline-sync.js
│
├── netlify/
│   └── functions/
│       └── inject-env.js
│
└── public/
    └── sw.js
```

## 7. Getting Started

### Clone the repository

```bash
git clone https://github.com/FaymusMike/NetworkPulse.git
cd NetworkPulse
```

### Install dependencies

```bash
npm install
```

### Build

```bash
npm run build
```

The repository includes a Netlify-oriented build configuration. Review the `package.json` and build script before deployment.

### Configure Firebase

Create a dedicated Firebase project and configure:

- Firebase Authentication.
- Cloud Firestore.
- Firebase Realtime Database.

Review the database paths and security rules before using the application.

### Configure external API integrations

The application contains configuration support for selected external providers, including:

- OpenRouter.
- IPInfo.
- VirusTotal.
- AbuseIPDB.

Use protected deployment configuration and trusted server-side functions for credentials that must remain private.

## 8. Important Configuration and Security Considerations

NetworkPulse contains several integrations that need attention before the application is used with real infrastructure information.

### Firebase project configuration

The current Firebase configuration references a project named `firstbank-biometrics`.

This does not match the NetworkPulse application identity. It should be replaced with a dedicated NetworkPulse Firebase project, and all associated database rules and paths should be reviewed.

### API credential handling

Private API credentials must not be exposed through browser-delivered JavaScript.

A deployment process that injects credentials into a client-side JavaScript file does not make those credentials secret. Any credential delivered to the browser can be inspected.

Sensitive API requests should be routed through trusted backend or serverless functions.

### Monitoring data

The current monitoring module generates simulated bandwidth, latency and packet-loss values. Real monitoring requires a trusted telemetry source connected to the infrastructure being monitored.

### Demonstration results

Some API clients return demonstration data when a provider is not configured or an external request fails. Such results must be distinguished from genuine provider responses.

### Database consistency

The application uses both Firestore and Realtime Database for different workflows. Their data paths and report queries should be reviewed to ensure that information written by one module is available to the modules that expect it.

### Access control

Authentication is present, but production use requires verification of role enforcement and Firebase security rules. A role selector in the registration form is not, by itself, sufficient protection for privileged operations.

NetworkPulse should therefore be treated as a development project rather than a fully audited network operations or security-monitoring platform.

## 9. Future Development Roadmap

- Replace the current Firebase project reference with a dedicated NetworkPulse project.
- Complete Firebase security rules and access-control enforcement.
- Connect monitoring to real network telemetry.
- Improve topology data validation and connection management.
- Complete offline conflict resolution and synchronisation.
- Move private API calls behind secure backend endpoints.
- Improve provider error handling and result provenance.
- Complete and validate AI integration configuration.
- Improve report consistency across Firestore and Realtime Database data.
- Add automated testing for major modules.
- Introduce stronger audit and incident-management workflows.

## 10. Project Ownership and Collaboration

This repository is publicly available for professional demonstration and technical review.

Public availability does not automatically grant permission to copy, redistribute, rebrand, commercially deploy or modify the source code for independent use.

I welcome authorised collaboration, further development and opportunities to improve or adapt the application. Please contact me to discuss permission, licensing or collaboration.

## 11. About the Developer

**Michael Adedeji Fayoyiwa**  
Frontend Software Engineer | React.js | JavaScript | AI-Integrated Web Applications

<p align="center">
  <a href="https://github.com/FaymusMike">
    <img src="https://img.shields.io/badge/GitHub-FaymusMike-181717?style=for-the-badge&logo=github" />
  </a>
  <a href="https://www.linkedin.com/in/michael-adedeji-fayoyiwa/">
    <img src="https://img.shields.io/badge/LinkedIn-Professional%20Profile-0A66C2?style=for-the-badge&logo=linkedin" />
  </a>
  <a href="mailto:fayosmichael@gmail.com">
    <img src="https://img.shields.io/badge/Email-Contact%20Me-EA4335?style=for-the-badge&logo=gmail" />
  </a>
</p>

---

<p align="center">
  <strong>Connecting network visibility, infrastructure management and security-oriented workflows through one modular application.</strong>
</p>
