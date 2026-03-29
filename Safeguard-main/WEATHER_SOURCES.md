# Weather Data Sources Configuration

This disaster management system integrates data from multiple government and international weather sources to provide accurate, real-time information.

## Primary Data Sources

### 1. India Meteorological Department (IMD)
- **Description**: Official source for weather data in India
- **Website**: https://mausam.imd.gov.in/
- **Data Provided**: 
  - Temperature, humidity, wind speed
  - Severe weather warnings
  - Cyclone tracking
  - Monsoon predictions

### 2. OpenWeatherMap API
- **Description**: Global weather data provider
- **Website**: https://openweathermap.org/
- **API Documentation**: https://openweathermap.org/api
- **Data Provided**:
  - Current weather conditions
  - 5-day forecast
  - Weather alerts
  - Air quality index

**Setup Instructions:**
1. Sign up at https://openweathermap.org/api
2. Get your API key
3. Update the API key in `/src/app/services/WeatherService.ts`
4. Replace `YOUR_OPENWEATHER_API_KEY` with your actual key

### 3. USGS Earthquake Data
- **Description**: United States Geological Survey earthquake monitoring
- **Website**: https://earthquake.usgs.gov/
- **API**: https://earthquake.usgs.gov/earthquakes/feed/v1.0/geojson.php
- **Data Provided**:
  - Real-time earthquake data
  - Magnitude and location
  - Depth and impact radius

### 4. National Cyclone Risk Mitigation Project (NCRMP)
- **Description**: Government of India cyclone monitoring
- **Data Provided**:
  - Cyclone tracking
  - Storm surge predictions
  - Coastal vulnerability data

### 5. National Disaster Response Force (NDRF)
- **Description**: Disaster response and alerts
- **Data Provided**:
  - Active disaster zones
  - Emergency response updates
  - Safety guidelines

## Additional Weather Sources (Optional)

### Google Weather API
- Basic weather information
- Location-based forecasts

### World Meteorological Organization (WMO)
- International weather standards
- Climate data

## API Integration Status

Current implementation uses:
- ✅ Mock data for development and testing
- ✅ Geocoding via OpenStreetMap Nominatim
- ⏳ OpenWeatherMap (requires API key)
- ⏳ USGS Earthquake API (public, no key required)
- ⏳ IMD API (requires registration)

## Data Update Frequency

- **Weather Data**: Every 10 minutes
- **Disaster Scanning**: Every 5 minutes
- **Location Updates**: On-demand via user request
- **Earthquake Data**: Real-time feed

## Privacy & Security

- Location data is only stored locally in the browser
- No sensitive user data is sent to external APIs
- All API calls are made client-side
- Users can deny location permissions

## Development vs Production

### Development Mode
- Uses mock data to simulate real weather conditions
- No API keys required
- Generates random alerts for testing

### Production Mode
To enable real APIs:
1. Obtain API keys from respective providers
2. Update `WeatherService.ts` with your keys
3. Remove mock data fallbacks
4. Set up proper error handling
5. Implement rate limiting

## Rate Limits

Be aware of API rate limits:
- OpenWeatherMap Free: 60 calls/minute
- USGS: No rate limit
- Nominatim Geocoding: 1 request/second

## Troubleshooting

### No Weather Data
- Check if API keys are configured
- Verify internet connectivity
- Check browser console for errors

### Location Not Working
- Ensure HTTPS connection (required for geolocation)
- Grant location permissions in browser
- Check if GPS is enabled on device

### Alerts Not Showing
- Verify disaster scanning interval is running
- Check if mock data is enabled
- Ensure notification permissions are granted

## Future Enhancements

- [ ] Integration with more regional weather services
- [ ] Machine learning for disaster prediction
- [ ] Historical weather data analysis
- [ ] Multi-language support for alerts
- [ ] Push notifications via service workers
- [ ] Offline mode with cached data

## Support

For issues related to data sources or API integration, please refer to:
- System documentation
- API provider documentation
- Government disaster management portals
