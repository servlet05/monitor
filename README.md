🛡️ SAT/VUCEM Real-Time Status Monitor

https://img.shields.io/badge/version-3.0.0-blue
https://img.shields.io/badge/license-MIT-green
https://img.shields.io/badge/status-production-brightgreen

A real-time monitoring dashboard for Mexican customs and tax services (SAT/VUCEM). This tool continuously checks the availability and response times of critical government portals, providing instant visual feedback through an elegant, modern interface.

🔴 Live Demo: (https://servlet05.github.io/monitor/)
📋 Table of Contents

    Features

    Monitored Services

    Technology Stack

    Installation

    Usage Guide

    Dashboard Components

    Real Monitoring

    Customization

    Troubleshooting

    Contributing

    License

    Acknowledgments

✨ Features
Core Functionality

    🔍 Real-time Service Monitoring - Direct HTTP/HTTPS checks to official government portals

    📊 Live Latency Measurements - Accurate response time tracking in milliseconds

    ✅ Actual Availability Calculations - Historical uptime based on real check results

    🚨 Instant Alerts - Visual and toast notifications for service disruptions

    📈 Historical Data - 30-point rolling window of performance metrics

User Experience

    🎨 Modern Glassmorphism Design - Beautiful, translucent UI with smooth animations

    🌓 Dark/Light Theme - Toggle between themes with persistent preference

    📱 Fully Responsive - Optimized for desktop, tablet, and mobile devices

    ⚡ Splash Screen - Professional loading animation with progress indicator

    💬 Toast Notifications - Non-intrusive real-time alerts

    🔧 Configurable Thresholds - Customizable latency warning limits

Data Management

    📥 CSV Export - Download complete event history

    📋 Event Logging - Detailed chronological record of all status changes

    🔥 Hourly Heatmap - Visual availability distribution by hour

    🎯 Service Filtering - Filter events by service or status type

🎯 Monitored Services
Service	URL	Criticality	Description
SAT Portal	sat.gob.mx	🔴 Critical	Main tax administration portal
VUCEM	ventanillaunica.gob.mx	🔴 Critical	Single window for foreign trade
Pagos SAT	aplicacionesc.mat.sat.gob.mx	🟡 High	Electronic payment validation
NOM Validation	aplicacionesc.mat.sat.gob.mx	🟡 High	Official Mexican standards
CAAAREM	caaarem.mx	🟢 Medium	Customs agents confederation
🛠 Technology Stack
Frontend

    HTML5 - Semantic structure

    CSS3 - Custom properties, animations, glassmorphism effects

    JavaScript (ES6+) - Async/await, modules, modern APIs

Libraries

    Chart.js 4.4.0 - Real-time data visualization

    Luxon 3.4.3 - Precise time manipulation

    Google Fonts (Inter) - Modern typography

Monitoring Techniques

    HEAD requests - Lightweight availability checks

    GET fallback - Secondary verification method

    Performance API - Accurate latency measurement

    AbortController - Configurable timeouts

    no-cors mode - Cross-origin resource fetching

📦 Installation
Option 1: Direct Download
bash

# Clone the repository
git clone https://github.com/yourusername/sat-vucem-monitor.git

# Navigate to directory
cd sat-vucem-monitor

# Open in browser
open index.html

Option 2: GitHub Pages Deployment

    Fork this repository

    Go to Settings → Pages

    Select main branch as source

    Save → Your site will be live at https://yourusername.github.io/repo-name

Option 3: Local Development
bash

# No build process required! Just serve the HTML
# Using Python
python -m http.server 8000

# Using Node.js
npx serve

# Using PHP
php -S localhost:8000

📖 Usage Guide
Quick Start

    Open the dashboard - The monitor starts automatically after the splash screen

    Observe real-time status - Each service card shows current health

    Respond to alerts - Toast notifications appear for service disruptions

    Analyze trends - Review latency charts and availability heatmaps

    Export data - Download CSV reports for documentation

Control Panel
Button	Function
▶️ Start Monitoring	Begin/resume service checks
⏸️ Pause	Temporarily halt monitoring
🔄 Reset	Clear history and restart
📊 Export	Download CSV event log
Configuration Options

    Check Interval: 10s, 30s, 1m, 5m

    Latency Threshold: 100-5000ms (default: 1000ms)

    Theme: Dark/Light toggle

    Filters: By service or status type

🎨 Dashboard Components
1. Service Status Cards

    Real-time status indicator (Online/Degraded/Offline)

    Current latency in milliseconds

    24-hour availability percentage

    Last check timestamp

    Service criticality badge

2. Latency Chart

    Multi-line graph for all services

    30-minute historical window

    Automatic scaling

    Hover tooltips with exact values

3. Availability Doughnut

    Overall uptime percentage per service

    Color-coded segments

    Live updating every check cycle

4. Hourly Heatmap

    12-hour availability visualization

    Color intensity based on performance

    Quick identification of problematic periods

5. Event History Log

    Chronological event list

    Status change tracking

    Response time recording

    HTTP status codes

    Filterable by service/status

🔬 Real Monitoring: How It Works
javascript

// Each service check follows this process:
1. Start performance timer
2. Send HEAD request with realistic headers
3. Measure response time
4. Evaluate:
   - < threshold → Online
   - ≥ threshold → Degraded
   - No response/timeout → Offline
5. Update history and UI
6. Log status changes
7. Trigger notifications if needed

Monitoring Characteristics

    Timeout: 10 seconds maximum wait

    Concurrency: Parallel service checks

    Headers: Browser-like to avoid blocking

    CORS: Handled via no-cors mode

    Cache: No-cache policy for fresh results

🔧 Customization
Adding New Services
javascript

// In the SERVICES array (line ~700)
{
    id: 'custom_service',
    name: 'Your Service Name',
    url: 'https://your-service.url',
    description: 'Service description',
    icon: '🔵',  // Emoji or character
    criticality: 'medium',  // critical/high/medium
    headers: {
        'User-Agent': 'Custom user agent',
        'Accept': 'text/html'
    }
}

Modifying Thresholds
javascript

// Default latency threshold (line ~730)
let latencyThreshold = 1000;  // Change to desired ms

// In the UI, users can adjust via input field
// Range: 100-5000ms

Theme Customization
css

/* Root variables for colors and effects */
:root {
    --color-online: #10b981;  /* Online status */
    --color-degraded: #f59e0b; /* Degraded status */
    --color-offline: #ef4444;  /* Offline status */
    --color-primary: #3b82f6;  /* Primary accent */
    --color-secondary: #8b5cf6; /* Secondary accent */
}

🔍 Troubleshooting
Common Issues & Solutions

Services always show offline

    ⚠️ CORS restrictions on some government portals

    ✅ The monitor still detects availability via no-cors mode

    ✅ Latency is still measured accurately

Slow initial loading

    ⚠️ Multiple simultaneous HEAD requests

    ✅ Normal behavior, splash screen covers initialization

Charts not updating

    ⚠️ JavaScript error or memory limit

    ✅ Click "Reset" button to clear and restart

    ✅ Check browser console for errors

Export not working

    ⚠️ Browser download restrictions

    ✅ Allow downloads in browser settings

    ✅ Try different browser

Browser Support
Browser	Version	Status
Chrome	60+	✅ Full
Firefox	55+	✅ Full
Safari	12+	✅ Full
Edge	79+	✅ Full
Opera	50+	✅ Full
🤝 Contributing

Contributions are welcome! Here's how you can help:

    Report bugs - Open an issue with detailed description

    Suggest features - New monitoring capabilities or UI improvements

    Add services - Propose new government portals to monitor

    Improve code - Submit pull requests for optimizations

    Translate - Add support for other languages

Development Guidelines

    Maintain no-dependencies approach (only CDN libraries)

    Preserve real monitoring philosophy (no simulations)

    Follow ES6+ standards

    Keep responsive design intact

    Document all functions

📄 License

This project is licensed under the MIT License - see the LICENSE file for details.
text

MIT License

Copyright (c) 2026 SAT/VUCEM Monitor Contributors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files...

🙏 Acknowledgments
Official Sources

    SAT - Servicio de Administración Tributaria

    VUCEM - Ventanilla Única de Comercio Exterior Mexicano

    CAAAREM - Confederación de Agentes Aduanales de la República Mexicana

Technical Inspiration

    Chart.js - Beautiful, simple charts

    Luxon - Modern datetime library

    Inter Font - Excellent typography

Community

Special thanks to the Mexican foreign trade community for feedback and testing.
📊 Project Status

https://img.shields.io/badge/monitoring-24/7-blue
https://img.shields.io/badge/build-passing-brightgreen
https://img.shields.io/badge/issues-0%2520open-success

Active Development - New features and improvements ongoing
📞 Support & Contact

    Issues: GitHub Issues

    Discussions: GitHub Discussions

    Email: adrian.servlet05@gmail.com

<div align="center"> <sub>Built with ❤️ for the Mexican foreign trade community</sub> <br> <sub>© 2024 - Real-time SAT/VUCEM Monitor</sub> </div>
🔄 Changelog
Version 3.0.0 (Current)

    ✨ Real monitoring - No simulations, actual HTTP checks

    🎨 Glassmorphism redesign - Modern UI/UX

    🌓 Dark/Light theme - Persistent preference

    📊 CSV export - Complete event history

    🔥 Hourly heatmap - Availability visualization

    ⚡ Performance optimized - Parallel checks, reduced latency

Version 2.0.0

    Added Chart.js integration

    Implemented status cards

    Toast notifications

Version 1.0.0

    Initial release

    Basic monitoring

    Static dashboard

Ready to deploy? ⚡ Install now and start monitoring Mexican customs services in real-time!
