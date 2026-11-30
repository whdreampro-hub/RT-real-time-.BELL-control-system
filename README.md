# **RT.BELL Control System - Complete Project Description**(RT stand for REMOTE CONTROL)

> **Electrical safety — mains voltage can cause fatal injury or fire.** The relay and bell wiring described in this guide may involve hazardous AC mains. Have all mains-side design, wiring, enclosure, earthing, fusing, and inspection performed by a qualified electrician in accordance with local electrical codes. Disconnect and verify isolation before any wiring work. Never connect mains voltage directly to an ESP32, Raspberry Pi, GPIO pin, or low-voltage breadboard. Test control logic with an isolated low-voltage load first; software controls are not a substitute for physical electrical protection.


## **1. PROJECT OVERVIEW**

**RT.BELL** (Real-Time Bell Control System) is a modern, web-based automation solution designed to replace traditional manual bell ringing systems in educational institutions, corporate offices, factories, and religious centers. The system combines the reliability of physical hardware with the flexibility of cloud-based management, allowing administrators to control bell schedules remotely in real-time

Unlike conventional timer-based systems, RT.BELL provides a hybrid approach where schedules can be programmed digitally but also overridden manually through a physical button interface. This ensures redundancy and flexibility in critical environments where bells mark important transitions (class changes, shift starts/ends, prayer times, etc.).

The system consists of three main components:
- **Web Dashboard** (React + Vite frontend) for schedule management and monitoring
- **Backend Server** (Node.js) for business logic and API endpoints
- **IoT Controller** (hardware) that physically rings the bell and communicates with the server

## **2. OBJECTIVES**

### Primary Objectives
1. **Automate Bell Scheduling** - Eliminate human error in ringing bells at precise times
2. **Provide Remote Management** - Allow admins to modify schedules from anywhere
3. **Enable Manual Override** - Maintain physical button for emergencies or unscheduled rings
4. **Ensure Reliability** - System continues functioning even during internet outages
5. **Create Audit Trail** - Log all bell rings (automatic and manual) for accountability

### Secondary Objectives
1. **Multi-location Support** - Manage bells across different buildings/campuses
2. **Customizable Bell Sounds** - Different tones for different events (start/end/emergency)
3. **Holiday/Exception Handling** - Automatically skip bells on holidays
4. **SMS/Email Notifications** - Alert admins if hardware malfunctions
5. **Mobile Responsive** - Manage from smartphones and tablets

## **3. TECHNOLOGY STACK**

### Frontend (Web Dashboard)
```
Core Framework: React 18 with Vite
State Management: Redux Toolkit or Zustand
UI Library: Material-UI or Tailwind CSS
HTTP Client: Axios
Real-time Updates: Socket.io-client
Date/Time Handling: Day.js or date-fns
Forms: React Hook Form + Zod validation
Charts: Recharts for analytics
PWA Support: Vite PWA plugin
```

### Backend (Server)
```
Runtime: Node.js with Express.js
Language: TypeScript for type safety
Database: PostgreSQL (primary) + Redis (caching)
ORM: Prisma or TypeORM
Authentication: JWT with refresh tokens
Real-time: Socket.io for live updates
Scheduling: node-cron or agenda
API Documentation: Swagger/OpenAPI
File Storage: AWS S3 or local storage
Email/SMS: Twilio or AWS SES/SNS
```

### DevOps & Infrastructure
```
Cloud Platform: AWS / Google Cloud / DigitalOcean
Containerization: Docker
CI/CD: GitHub Actions
Monitoring: Prometheus + Grafana
Logging: Winston + ELK Stack
Reverse Proxy: Nginx
SSL: Let's Encrypt
```

## **4. HOW IT WORKS - SYSTEM PROCESS**

### System Architecture Flow real

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│   Web Dashboard │────▶│   Node.js API   │────▶│   PostgreSQL    │
│   (React/Vite)  │◀────│   + Socket.io   │◀────│   + Redis       │
└─────────────────┘     └────────┬────────┘     └─────────────────┘
                                 │
                         MQTT/WebSocket
                                 │
                         ┌────────▼────────┐
                         │   IoT Controller│
                         │   (ESP32/RPi)   │
                         └────────┬────────┘
                                 │
                         ┌────────▼────────┐
                         │   Relay Module  │
                         └────────┬────────┘
                                 │
                         ┌────────▼────────┐
                         │   Physical Bell  │
                         └─────────────────┘
```

### Detailed Process Flow

#### A. Schedule Creation & Management
1. **Admin logs into** React dashboard (authenticated via JWT)
2. **Creates schedules** with parameters:
   - Time (HH:MM format)
   - Days of week (Monday-Friday selection)
   - Bell duration (seconds)
   - Bell type (start/end/emergency)
   - Holiday exceptions
3. **Frontend validates** data using Zod and sends POST request to `/api/schedules`
4. **Node.js backend**:
   - Stores schedule in PostgreSQL
   - Updates Redis cache for fast retrieval
   - Emits Socket.io event to connected IoT controllers

#### B. Automated Bell Triggering
1. **Node.js scheduler** (node-cron) runs every minute checking:
   - Current time against active schedules
   - Current day against schedule days
   - Holiday calendar exceptions
2. **When match found**, backend:
   - Creates log entry in database
   - Sends trigger command via MQTT/WebSocket to specific IoT controller
   - Updates dashboard in real-time via Socket.io
3. **IoT controller** receives command:
   - Activates relay for specified duration
   - Monitors current flow to confirm bell rang
   - Sends confirmation back to server
4. **Backend updates** dashboard with success/failure status

#### C. Manual Button Override
1. **Physical button** connected to IoT controller is pressed
2. **Controller detects** interrupt and:
   - Immediately activates relay (rings bell)
   - Sends manual trigger event to server
   - Stores event locally in case of network failure
3. **Server receives** manual trigger:
   - Logs manual activation with timestamp
   - Updates dashboard in real-time
   - Sends notification to admins (optional)

#### D. Schedule Stop/Start Control
1. **Admin toggles** schedule status in dashboard:
   - "Pause Schedule" button stops all automated bells
   - "Resume Schedule" reactivates scheduled rings
2. **Frontend sends** PUT request to `/api/schedules/:id/status`
3. **Backend**:
   - Updates schedule status in database
   - Clears/populates Redis cache accordingly
   - Sends status change to IoT controller
   - Updates all connected dashboards via Socket.io

#### E. Offline Mode Handling
1. **IoT controller** maintains local schedule copy in EEPROM
2. **If internet down**, controller:
   - Continues ringing based on stored schedule
   - Queues manual button events locally
3. **When connection restored**, controller:
   - Syncs queued events with server
   - Receives any schedule updates
   - Confirms all bells rang correctly

## **5. HARDWARE COMPONENTS**

### Primary Controller Options

#### Option A: ESP32 (Recommended - Cost-effective & WiFi)
```
- Microcontroller: ESP32-WROOM-32
- Features: Built-in WiFi, Bluetooth, dual-core
- Pros: Low cost, low power, established IoT ecosystem
```

#### Option B: Raspberry Pi (For advanced features)
```
- Model: Raspberry Pi Zero 2 W or Pi 3/4
- Features: Full Linux OS, more processing power
- Pros: Can run local database, easier debugging
```

### Required Components
```
1. Relay Module (for high-voltage bell):
   - Type: 1-channel 5V opto-isolated relay
   - Rating: 250VAC/10A or 30VDC/10A
   

2. Real-Time Clock (for offline accuracy):
   - Module: DS3231 (more accurate) or DS1307
   - Features: Battery backup, temperature compensation
   

3. Power Supply:
   - Input: 110-240V AC to 5V DC
   - Output: 2A minimum
   

4. Physical Button:
   - Type: Momentary push button (waterproof optional)
   - Features: LED indicator optional
   

5. Enclosure:
   - Type: IP54 rated (dust/water resistant)
   - Material: ABS plastic or metal
   

6. Additional Components:
   - Voltage level shifter (if needed)
   - Resistors (10kΩ for pull-up/down)
   - Terminal blocks for wiring
   - LED indicators for power/status
   - Buzzer for local testing
```



## **6. MONETIZATION STRATEGY**



### Revenue Model 2: SaaS Subscription

#### Monthly/Annual Plans
```
1. Starter: $19/month or $190/year
   - Up to 3 bells
   - Basic scheduling
   - Email support

2. Business: $49/month or $490/year
   - Up to 10 bells
   - Advanced scheduling
   - Manual button support
   - Phone/email support

3. Enterprise: $99/month or $990/year
   - Unlimited bells
   - API access
   - Custom features
   - 24/7 priority support
```

### Revenue Model 3: Hybrid Approach

```
Hardware Setup Fee: discuss (covers device + installation)
+ 
Monthly Maintenance: discuss/month (cloud hosting + support)
OR
Annual Maintenance: discuss/year (2 months free)
```

### Additional Revenue Streams

#### 1. Installation Services
- **Basic Installation**: $99 (plug-and-play setup)
- **Professional Installation**: $299 (wiring, configuration, training)
- **Multi-site Installation**: Custom quote

#### 2. Custom Development
- **Custom Bell Sounds**: discuss/sound (recording + integration)
- **API Integration**: discuss+ (connect with school management systems)
- **White-label Solution**: discuss+ (rebrand as your own product)

#### 3. Maintenance Contracts
- **Annual Maintenance**: discuss/year (software updates + hardware warranty)
- **Emergency Support**: discuss/hour (after-hours support)
- **Hardware Replacement**: Cost + 20% markup

#### 4. Add-on Modules
- **SMS Notification Pack**: discuss/month (alert admins on missed rings)
- **Advanced Analytics**: discuss/month (usage reports, predictive maintenance)
- **Mobile App Access**: discuss/month per user

### Market Analysis & Target Customers

```
Primary Markets:
1. Schools (K-12): 100,000+ in US alone
2. Universities: 4,000+ in US
3. Manufacturing Plants: 250,000+ in US
4. Corporate Offices: Millions worldwide
5. Religious Centers: 300,000+ in US
6. Senior Living Facilities: 30,000+ in US
```
### Competitive Advantages

1. **Real-time Control**: Unlike traditional timers, admins can stop/start remotely
2. **Dual Operation**: Both automatic scheduling AND manual button
3. **Modern Dashboard**: React-based interface vs. clunky legacy systems
4. **Affordable**: 50-70% cheaper than commercial systems ($1,000+)
5. **Scalable**: From single bell to entire campus
6. **Data-driven**: Analytics for usage patterns and optimization

---

## **CONCLUSION**

RT.BELL combines modern web technologies with reliable IoT hardware to solve a universal problem: the need for accurate, flexible, and controllable bell systems. With a low barrier to entry (under $40 hardware cost) and multiple revenue streams, this project has excellent potential for profitability while providing genuine value to educational and commercial institutions.

The React + Node.js stack ensures a modern, maintainable codebase that can easily scale, while the hardware design prioritizes reliability and offline functionality. By targeting the gap between expensive commercial systems and unreliable manual methods, RT.BELL positions itself as the smart choice for the 21st-century facility management.

**Next Steps:**
1. Build MVP prototype (ESP32 + basic relay)
2. Develop React dashboard with schedule management
3. Create Node.js backend with cron scheduling
4. Test with 1-2 pilot customers
5. Iterate based on feedback
6. Scale marketing and sales efforts
