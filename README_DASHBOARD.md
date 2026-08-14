# 🔍 Network Monitoring Dashboard

A modern, professional frontend dashboard for visualizing network events, monitoring device connectivity, and tracking security alerts.

## Features

✨ **Real-time Network Monitoring**
- Live device status tracking
- Event count aggregation
- Critical alert notifications

📊 **Network Statistics**
- Devices Online counter
- Suspicious Events tracker
- Critical Alerts monitor
- Color-coded severity indicators

🎯 **Top Source IPs**
- Ranked list of suspicious IP addresses
- Event count per IP
- Severity classification (Low/Medium/High)
- Last seen timestamps

⚠️ **Alert System**
- Real-time alert feed
- Color-coded severity levels (Critical/Warning/Info)
- Animated alert indicators
- Timestamp tracking

🎨 **Modern UI**
- Dark theme optimized for SOC monitoring
- Professional color scheme
- Responsive design
- Smooth animations and transitions

## Technology Stack

- **React 18** - UI framework
- **TypeScript** - Type safety
- **Vite** - Fast build tool
- **CSS3** - Styling with CSS variables
- **Oxlint** - Code linting

## Getting Started

### Prerequisites
- Node.js 18+ installed
- npm or yarn package manager

### Installation

```bash
cd network-monitoring-dashboard
npm install
```

### Development

Start the development server with hot module replacement:

```bash
npm run dev
```

The dashboard will be available at `http://localhost:5173/`

### Build for Production

```bash
npm run build
```

### Preview Production Build

```bash
npm run preview
```

## Project Structure

```
network-monitoring-dashboard/
├── src/
│   ├── App.tsx          # Main dashboard component
│   ├── App.css          # Dashboard styles
│   ├── index.css        # Global styles
│   ├── main.tsx         # Entry point
│   └── assets/          # Static assets
├── index.html           # HTML template
├── package.json         # Dependencies
├── tsconfig.json        # TypeScript config
└── vite.config.ts       # Vite configuration
```

## Component Overview

### App.tsx
The main component containing:
- **Dashboard Header**: Title and subtitle
- **Network Status Section**: Three key metric cards (Devices Online, Suspicious Events, Critical Alerts)
- **Top Source IPs Section**: Table showing the most active source IPs with event counts and severity
- **Recent Alerts Section**: Scrollable list of recent security alerts

### Styling
- **App.css**: All dashboard-specific styles with dark theme
- **index.css**: Global CSS variables and reset styles

## Data Structure

### NetworkEvent Interface
```typescript
interface NetworkEvent {
  id: number
  sourceIp: string
  eventCount: number
  severity: 'low' | 'medium' | 'high'
  lastSeen: string
}
```

### Alert Interface
```typescript
interface Alert {
  id: number
  message: string
  severity: 'info' | 'warning' | 'critical'
  timestamp: string
}
```

## Customization

### Adding Real Data
Replace the sample data in `App.tsx` with real network log data:

1. Modify the `networkStatus` state to receive live data
2. Update the `topSourceIps` array with real IP data
3. Connect `recentAlerts` to your alert system

### Color Customization
Edit CSS variables in `App.css`:
- `--accent-green`: Online/Low severity color
- `--accent-orange`: Suspicious/Medium severity color
- `--accent-red`: Critical alert color
- `--bg-primary`, `--bg-secondary`: Background colors

### Data Integration
The dashboard is ready to be connected to:
- Real network logs (from Suricata, Zeek, etc.)
- Intrusion Detection Systems (IDS)
- Firewall logs
- Network monitoring tools

## Learning Outcomes

By building and extending this dashboard, you'll learn:

- **TCP/IP Networking**: Understanding network communication
- **DNS**: Domain name resolution concepts
- **HTTP/HTTPS**: Web protocol fundamentals
- **Ports**: Network service identification
- **IP Addresses**: Network addressing and routing
- **Network Logs**: Parsing and analyzing network events
- **IDS Concepts**: Intrusion Detection System principles
- **SOC Operations**: Security Operations Center workflows
- **React Development**: Component-based UI development
- **TypeScript**: Type-safe JavaScript development
- **CSS Grid/Flexbox**: Modern responsive layouts

## Next Steps

1. **Connect to Real Data**
   - Integrate with your lab's network logs
   - Set up API endpoints for live data

2. **Add Interactivity**
   - Click on IPs to see detailed logs
   - Filter alerts by severity
   - Export data to CSV

3. **Enhance Visualization**
   - Add charts with Chart.js or D3.js
   - Network topology graphs
   - Timeline views

4. **Advanced Features**
   - Real-time notifications
   - User authentication
   - Data persistence
   - Custom alert rules

## Resources for Learning

### Networking Fundamentals
- TCP/IP Protocol Suite
- OSI Model layers
- DNS protocol (RFC 1035)
- HTTP/HTTPS standards

### Security Monitoring
- IDS/IPS basics
- Log analysis techniques
- Alert correlation
- Incident response workflows

### Tools to Explore
- Wireshark - Network packet analysis
- tcpdump - Packet capture
- Suricata - Network security monitoring
- Zeek - Network intelligence framework
- ELK Stack - Log aggregation and analysis

## License

MIT

## Support

For questions or suggestions, refer to the comments in the source code or enhance the dashboard based on your specific needs.

---

**Happy Learning!** 🚀 This dashboard is an excellent foundation for understanding network security monitoring and SOC operations.
