# Smart Krishi Voice

**KrishiMitra** - An intelligent voice-powered agricultural assistant designed to empower farmers with real-time data, smart recommendations, and AI-driven insights for optimal crop management.

## Overview

Smart Krishi Voice is a comprehensive web application that combines Internet of Things (IoT) sensor data, weather forecasting, and artificial intelligence to provide farmers with actionable insights for irrigation, crop health, and farm management. The application features a voice-enabled AI chat assistant that allows farmers to interact naturally with the system, making technology accessible even to those with limited literacy or smartphone experience.

## Key Features

### 🌱 Real-Time Sensor Monitoring
- Live soil moisture, temperature, and humidity tracking
- Manual sensor control for testing scenarios
- Historical data visualization with interactive charts
- Automated data collection every minute

### 🌤️ Weather Integration
- Current weather conditions with geolocation support
- 5-day weather forecast with precipitation predictions
- Automatic city detection or manual location input
- Fallback mechanisms for reliable data access

### 🤖 AI-Powered Recommendations
- Smart irrigation scheduling based on sensor data and weather
- Crop-specific recommendations (wheat, rice, etc.)
- Confidence scoring for decision reliability
- Real-time advice updates

### 💬 Voice-Enabled Chat Assistant
- Natural language processing for farmer queries
- Multilingual support potential
- Contextual responses based on current farm conditions
- Voice input capabilities for hands-free operation

### 📊 Data Visualization
- Interactive dashboards with sensor trends
- Weather forecast charts
- Historical data analysis
- Responsive design for mobile and desktop

## Technology Stack

### Frontend
- **React 18** with TypeScript for type-safe development
- **Vite** for fast build tooling and development server
- **ShadCN UI** components with Radix UI primitives
- **Tailwind CSS** for responsive styling
- **React Router** for client-side navigation
- **React Query** for efficient data fetching and caching

### Backend & APIs
- **Supabase** for backend-as-a-service and edge functions
- **OpenWeather API** for weather data and forecasts
- **Geolocation API** for automatic location detection

### Development Tools
- **ESLint** for code quality
- **TypeScript** for type checking
- **PostCSS** and **Autoprefixer** for CSS processing

## Architecture

The application follows a modern React architecture with:
- Component-based UI with reusable ShadCN components
- Custom hooks for data management and side effects
- TypeScript interfaces for type safety
- Modular structure with separate concerns (components, hooks, types, integrations)

## Getting Started

### Prerequisites
- Node.js (v18 or higher)
- npm or yarn package manager
- OpenWeather API key
- Supabase account (for backend functions)

### Local Development

```sh
# Clone the repository
git clone <repository-url>
cd smart-krishi-voice-main

# Install dependencies
npm install

# Start development server
npm run dev
```

### Environment Variables

Create a `.env` file in the root directory with the following variables:

```env
# OpenWeather API key for frontend weather data
VITE_OPENWEATHER_API_KEY=your_openweather_api_key_here

# Supabase configuration
VITE_SUPABASE_URL=your_supabase_url
VITE_SUPABASE_PUBLISHABLE_KEY=your_supabase_publishable_key

# OpenWeather API key for Supabase Edge Functions
OPENWEATHER_API_KEY=your_openweather_api_key_here
```

### Build for Production

```sh
# Build the application
npm run build

# Preview the production build
npm run preview
```

## Features in Detail

### Sensor Data Simulation
The application includes realistic sensor data simulation that mimics IoT devices in the field. Users can manually adjust soil moisture levels to test different scenarios and see how recommendations change accordingly.

### Weather Integration
Weather data is fetched from OpenWeather API with intelligent fallbacks:
- Primary: Geolocation-based weather
- Secondary: User-specified city
- Error handling with user notifications

### AI Recommendations
The recommendation engine considers multiple factors:
- Current soil moisture levels
- Temperature and humidity
- Weather forecast for upcoming days
- Crop type and growth stage

### Chat Assistant
The AI chat component provides:
- Contextual responses based on current sensor data
- Natural language understanding
- Integration with Supabase edge functions for AI processing

## Project Structure

```
smart-krishi-voice-main/
├── src/
│   ├── components/          # Reusable UI components
│   │   ├── ui/             # ShadCN UI components
│   │   ├── Dashboard.tsx   # Main sensor dashboard
│   │   ├── WeatherWidget.tsx
│   │   ├── RecommendationPanel.tsx
│   │   └── FarmerChat.tsx  # AI chat assistant
│   ├── hooks/              # Custom React hooks
│   ├── integrations/       # External service integrations
│   │   └── supabase/       # Supabase client and types
│   ├── lib/                # Utility functions
│   ├── pages/              # Route components
│   └── types/              # TypeScript type definitions
├── supabase/               # Backend edge functions
├── public/                 # Static assets
└── package.json            # Dependencies and scripts
```

## Contributing

Contributions are welcome! Please feel free to submit issues, feature requests, or pull requests.

## License

This project is licensed under the MIT License - see the LICENSE file for details.

---

<img width="2796" height="1476" alt="image" src="https://github.com/user-attachments/assets/c14edd67-7aa2-44b2-b2bd-1ba38cea3db5" />
<img width="2446" height="1249" alt="image" src="https://github.com/user-attachments/assets/e8010cc7-a80d-46f3-a07a-c09137c3b2a3" />
<img width="2401" height="1362" alt="image" src="https://github.com/user-attachments/assets/cefeadbc-b22d-429f-bb3e-f9ef77cdc8b7" />
<img width="2492" height="1278" alt="image" src="https://github.com/user-attachments/assets/8a06d3d8-e8ae-4ae7-a970-d9504ddf7c86" />
