# SafeGuard - Disaster Management System

## 🚨 Overview

SafeGuard is a comprehensive disaster management and emergency response system designed for real-time monitoring, incident reporting, and emergency coordination. The system serves both citizens and emergency response administrators.

## ✨ Key Features

### For Citizens (User Dashboard)

1. **Real-Time Weather Monitoring**
   - Live temperature, wind speed, humidity, and pressure data
   - Weather condition updates every 10 minutes
   - Data sources: India Meteorological Department (IMD), OpenWeatherMap, WMO

2. **Location-Based Services**
   - Automatic location detection (with user permission)
   - 10km radius monitoring zone visualization
   - Any city in India supported (not limited to Jaipur)
   - Interactive map with OpenStreetMap integration

3. **Emergency SOS System**
   - One-tap emergency alert button
   - Automatic notification to admin panel
   - Audio alert system
   - Real-time location sharing with authorities

4. **Disaster Alerts**
   - Background scanning every 5 minutes
   - Alerts for:
     - Earthquakes (USGS data)
     - Cyclones (NCRMP data)
     - Heat waves
     - Floods
     - Storms
     - Heavy rainfall
   - Multiple severity levels: Low, Medium, High, Critical

5. **Incident Reporting**
   - Report fires, accidents, floods, medical emergencies
   - Add description and severity level
   - Automatic timestamp and GPS coordinates
   - Track report status (Pending → Ongoing → Resolved)

6. **User Interface Features**
   - Left sidebar navigation
   - Dark/Light theme support
   - Real-time notifications
   - Mobile responsive design
   - Dashboard, Map, Reports, Alerts, and Settings sections

### For Administrators (Admin Panel)

1. **Emergency Report Management**
   - Real-time incoming reports
   - Audio alarm for new emergencies
   - Report status tracking (New → Ongoing → Resolved)
   - Detailed reporter information (name, email, location)

2. **Resource Management**
   - Track ambulances, fire trucks, police vehicles
   - Monitor emergency kits and rescue equipment
   - Real-time availability status

3. **Team Coordination**
   - Manage emergency response teams
   - Track team locations and status
   - Monitor active/standby teams
   - Team member count and locations

4. **City Operations**
   - Supports any city (currently optimized for testing in Jaipur)
   - Location-based incident mapping
   - City-specific resource allocation

## 🚀 Getting Started

### Login Process

1. Open the application
2. Choose your role:
   - **Citizen Login**: For regular users to report incidents and receive alerts
   - **Admin Login**: For police stations and emergency response coordinators

3. Fill in required information:
   - **Email**: Your email address
   - **Full Name**: Your complete name
   - **City**: Enter ANY city where you reside (e.g., Mumbai, Delhi, Bangalore, Kolkata, Chennai, etc.)

4. Click "Continue" or "Access Admin Panel"

### First-Time Setup

When you first log in as a citizen:

1. **Grant Location Permission**
   - The system will request location access
   - This enables accurate 10km radius monitoring
   - You can update location anytime from Settings

2. **Explore the Dashboard**
   - View real-time weather data
   - Check active disaster alerts
   - Familiarize yourself with the SOS button

## 📱 Using the System

### Sidebar Navigation

Click the menu icon (☰) or use the left sidebar to access:

- **Dashboard**: Overview of weather and alerts
- **Map View**: Your location with 10km radius
- **My Reports**: Track your incident reports
- **Alerts**: View all disaster notifications
- **Settings**: Manage preferences and data sources

### Emergency Situations

#### If You Need Help:
1. Click the red "EMERGENCY SOS" button
2. System automatically sends:
   - Your location
   - Timestamp
   - User information to authorities
3. Emergency audio alert plays
4. Authorities are notified immediately

#### Reporting an Incident:
1. Click "Submit Incident Report"
2. Select incident type (Fire, Accident, Flood, etc.)
3. Choose severity level
4. Add detailed description
5. Submit - your location is automatically included

### Weather Monitoring

The system displays:
- **Temperature**: Current and "feels like"
- **Wind**: Speed and direction indicator
- **Humidity**: Percentage and atmospheric pressure
- **Visibility**: Current visibility range
- **Cloudiness**: Cloud cover percentage
- **Active Alerts**: Count of ongoing disaster alerts

### Understanding Alerts

Alert severity levels:
- 🟡 **Low**: Be aware, no immediate action needed
- 🟠 **Medium**: Stay informed, prepare if necessary
- 🔴 **High**: Take precautions, follow guidelines
- ⚫ **Critical**: Immediate action required

## 🎨 Theme Customization

Switch between light and dark modes:
1. Open the sidebar
2. Click the theme toggle button at the bottom
3. Choose "Dark Mode" or "Light Mode"
4. Preference is saved automatically

## 📊 Data Sources

### Government Sources
- **India Meteorological Department (IMD)**: Weather data
- **USGS**: Earthquake monitoring
- **National Cyclone Risk Mitigation Project**: Cyclone tracking
- **National Disaster Response Force**: Emergency alerts

### International Sources
- **OpenWeatherMap**: Global weather data
- **World Meteorological Organization**: Climate standards
- **Google Weather**: Additional forecasts

### Update Frequencies
- Weather data: Every 10 minutes
- Disaster scanning: Every 5 minutes
- Earthquake feed: Real-time
- Location updates: On-demand

## 🔒 Privacy & Security

- Location data stored only in your browser
- No data sent to external servers without permission
- Secure HTTPS connection required
- User data encrypted
- No tracking or analytics without consent

## ⚙️ Settings

### Location Settings
- Update current location
- Grant/revoke location permissions
- View current coordinates

### Notification Preferences
- High severity alerts: Enabled by default
- Weather updates: Every 10 minutes
- Earthquake alerts: Real-time

### Data Sources
View all active data sources and their update frequencies

## 🆘 Emergency Contacts

In case of emergency, you can also call:
- **All-India Emergency**: 112
- **Police**: 100
- **Fire**: 101
- **Ambulance**: 102
- **Disaster Management**: 108
- **Women Helpline**: 1091

## 🐛 Troubleshooting

### Location Not Working
- Ensure HTTPS connection
- Grant location permission when prompted
- Enable GPS on your device
- Check browser settings

### Weather Data Not Updating
- Check internet connection
- Verify you're not blocking API requests
- Try updating location manually
- Contact support if issue persists

### Alerts Not Showing
- Ensure notifications are enabled
- Check if background scanning is active
- Verify internet connectivity
- Look in the Alerts section in sidebar

### Map Not Loading
- Check internet connection
- Allow map tile loading in browser
- Try refreshing the page
- Clear browser cache if needed

## 📞 Support

For technical support or to report issues:
- Contact your local emergency services for actual emergencies
- For system issues, contact your administrator
- Check the documentation at /WEATHER_SOURCES.md

## 🔄 Updates

The system automatically:
- Updates weather data every 10 minutes
- Scans for disasters every 5 minutes
- Syncs reports in real-time
- Maintains connection with authorities

## ⚡ Tips for Best Experience

1. **Keep Location Enabled**: For accurate local alerts
2. **Allow Notifications**: To receive timely warnings
3. **Keep App Open**: For real-time monitoring
4. **Update Regularly**: Manually refresh weather data when needed
5. **Test SOS**: (Do NOT press during testing) Familiarize yourself with location
6. **Add Details**: When reporting incidents, be specific
7. **Check Settings**: Review data sources and preferences
8. **Use Dark Mode**: For comfortable night-time monitoring

## 🌍 Multi-City Support

The system works anywhere in India:
- Enter your city during login
- Map automatically centers on your location
- Weather data specific to your area
- Alerts relevant to your region
- Local emergency services coordination

## 📈 Future Enhancements

Coming soon:
- Push notifications
- Offline mode
- Historical data analysis
- Multi-language support
- SMS alerts
- Voice commands
- AR navigation for emergencies

---

**Remember**: SafeGuard is designed to help save lives. Use responsibly and only activate SOS in genuine emergencies.

**Stay Safe, Stay Alert! 🛡️**
