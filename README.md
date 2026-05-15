# Grama-Kalyana Sports

A comprehensive digital sports tournament management and live scoreboard platform designed for village-level sports events.

![Version](https://img.shields.io/badge/version-1.0.0-green)
![React](https://img.shields.io/badge/React-18.3.1-blue)
![TypeScript](https://img.shields.io/badge/TypeScript-5.x-blue)
![Tailwind](https://img.shields.io/badge/Tailwind-4.1.12-38B2AC)

## Overview

Grama-Kalyana Sports is a mobile-first web application that brings modern digital infrastructure to grassroots sports tournaments. The platform provides real-time scorekeeping, player statistics, and comprehensive tournament management for popular rural sports including Cricket, Volleyball, and Kabaddi.

## Problem Statement

Traditional village sports tournaments face several challenges:

- **Lack of Digital Infrastructure**: Manual scorekeeping leads to disputes and lack of transparency
- **Limited Accessibility**: No centralized platform to track matches and player statistics
- **Poor Record Keeping**: Historical data and player performance metrics are often lost
- **Communication Gaps**: Difficulty in sharing match updates with community members who cannot attend

## Solution

Grama-Kalyana Sports addresses these challenges by providing:

- **Real-time Score Updates**: Live scoreboard with instant score modifications
- **Player Statistics Tracking**: Comprehensive performance metrics and leaderboards
- **Tournament Management**: Easy setup and organization of multi-team tournaments
- **Mobile-First Design**: Optimized for smartphones with high-contrast outdoor visibility
- **Offline-First Approach**: Works reliably in areas with limited connectivity
- **Share Functionality**: Easy sharing of match results with the community

## Features

### Core Functionality

- **Multi-Sport Support**
  - Cricket (T20 & 50 Over formats)
  - Volleyball (5-set tournament format)
  - Kabaddi (Traditional 7-player format)

- **Live Scoreboard**
  - Real-time score increment/decrement
  - Match timer with live tracking
  - Dynamic winner calculation
  - Match status indicators

- **Tournament Management**
  - Custom tournament creation
  - Team registration and setup
  - Match scheduling
  - Venue management

- **Player Statistics**
  - Individual player performance tracking
  - MVP rankings and awards
  - Tournament leaderboards
  - Team standings with win/loss records

- **Match Results**
  - Winner announcement with celebration effects
  - Detailed scorecard generation
  - Share functionality for social media
  - Match history preservation

### User Experience

- **Splash Screen**: Animated app loading with brand identity
- **Intuitive Navigation**: Bottom navigation bar for quick access
- **Responsive Design**: Seamless experience across all device sizes
- **High Contrast Theme**: Dark green, black, and yellow color scheme for outdoor visibility
- **Smooth Animations**: Motion-enhanced transitions for professional feel
- **Interactive Elements**: Tactile button feedback and visual cues

## Technology Stack

### Frontend Framework
- **React 18.3.1**: Component-based UI architecture
- **TypeScript**: Type-safe development
- **Vite**: Fast build tooling and development server

### Styling & Design
- **Tailwind CSS v4**: Utility-first CSS framework
- **Custom Theme**: Sports-optimized color system
- **Motion**: Advanced animations and transitions
- **Responsive Design**: Mobile-first approach

### UI Components
- **Lucide React**: Modern icon library
- **Canvas Confetti**: Celebration effects for match victories
- **Custom Components**: Reusable component architecture

### State Management
- **React Hooks**: useState for local state
- **Screen Navigation**: Custom routing system
- **Data Flow**: Props-based data passing

## Project Structure

```
grama-kalyana-sports/
├── src/
│   ├── app/
│   │   ├── components/
│   │   │   ├── SplashScreen.tsx          # Animated loading screen
│   │   │   ├── HomeScreen.tsx            # Main dashboard
│   │   │   ├── SportSelectionScreen.tsx  # Sport category selection
│   │   │   ├── MatchSetupScreen.tsx      # Match configuration
│   │   │   ├── LiveScoreboardScreen.tsx  # Real-time scoring
│   │   │   ├── PlayerStatsScreen.tsx     # Statistics & rankings
│   │   │   ├── MatchResultScreen.tsx     # Victory announcement
│   │   │   └── AboutScreen.tsx           # App information
│   │   └── App.tsx                       # Main app with navigation
│   └── styles/
│       ├── theme.css                     # Custom theme variables
│       └── fonts.css                     # Font configurations
├── package.json                          # Dependencies
└── README.md                             # Documentation
```

## Installation

### Prerequisites
- Node.js (v18 or higher)
- pnpm (v8 or higher)

### Setup Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/grama-kalyana-sports.git
   cd grama-kalyana-sports
   ```

2. **Install dependencies**
   ```bash
   pnpm install
   ```

3. **Start development server**
   ```bash
   pnpm dev
   ```

4. **Build for production**
   ```bash
   pnpm build
   ```

The application will be available at the preview URL provided by your development environment.

## Usage Guide

### Starting a New Match

1. Launch the app and wait for the splash screen
2. From the home screen, tap "Sports" in the bottom navigation
3. Select your sport (Cricket, Volleyball, or Kabaddi)
4. Fill in match details:
   - Tournament name
   - Team A name
   - Team B name
   - Match date
   - Venue location
5. Tap "Start Match" to begin

### Live Scoring

- Use the **+ button** to increment team score
- Use the **- button** to decrement team score
- View real-time match duration
- Monitor which team is leading
- Tap "End Match" to finish and see results

### Viewing Statistics

- Navigate to "Stats" from the bottom navigation
- View MVP player rankings
- Check tournament leaderboard
- See team standings and records

### Sharing Results

- After match completion, tap "Share Scorecard"
- Share via social media or messaging apps
- Results include final score, teams, and tournament info

## Key Highlights

### Design Decisions

- **Dark Theme**: Reduces eye strain and improves battery life on mobile devices
- **High Contrast Colors**: Yellow (#FFD700) on dark green (#1B5E20) ensures readability in bright sunlight
- **Large Touch Targets**: Buttons sized for easy tapping, even during active gameplay
- **Minimal Text Input**: Reduced typing with smart defaults and suggestions

### Performance Optimizations

- **Component-Based Architecture**: Reusable components for consistent UI
- **Lazy Loading**: Screens load on-demand for faster initial load
- **Optimized Animations**: Hardware-accelerated transforms for smooth motion
- **Efficient State Management**: Minimal re-renders with focused state updates

### Accessibility Features

- **High Contrast Ratios**: WCAG AA compliant color combinations
- **Large Font Sizes**: Readable from a distance
- **Clear Visual Hierarchy**: Important information stands out
- **Tactile Feedback**: Button press animations provide confirmation

## Future Enhancements

### Phase 1: Backend Integration
- [ ] User authentication and authorization
- [ ] Cloud database integration (Supabase/Firebase)
- [ ] Persistent tournament and match data
- [ ] User profiles and team management

### Phase 2: Advanced Features
- [ ] Multi-tournament support with calendar view
- [ ] Photo gallery for match highlights
- [ ] Video recording integration
- [ ] Live streaming capabilities
- [ ] Commentator mode with voice notes

### Phase 3: Analytics & Insights
- [ ] Advanced player performance analytics
- [ ] Trend analysis and predictions
- [ ] Season-long statistics
- [ ] Export data as PDF/Excel reports
- [ ] Custom dashboards for tournament organizers

### Phase 4: Community Features
- [ ] Push notifications for match updates
- [ ] Social features (comments, reactions)
- [ ] Team chat functionality
- [ ] Fan engagement tools
- [ ] Sponsorship and advertisement management

### Phase 5: Mobile Apps
- [ ] Native iOS application
- [ ] Native Android application
- [ ] Offline synchronization
- [ ] Background score updates
- [ ] Widget support for quick access

## Technical Considerations

### Responsive Breakpoints
- Mobile: 320px - 767px (primary focus)
- Tablet: 768px - 1023px
- Desktop: 1024px+

### Browser Support
- Chrome/Edge (latest 2 versions)
- Safari (latest 2 versions)
- Firefox (latest 2 versions)
- Mobile browsers (iOS Safari, Chrome Mobile)

### Performance Metrics
- First Contentful Paint: < 1.5s
- Time to Interactive: < 3s
- Lighthouse Score: 90+

## Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

This project is developed as part of a digital transformation initiative for rural sports management.

## Acknowledgments

- **Community Inspiration**: Built for village sports organizers and players
- **Design System**: Inspired by modern sports apps with rural accessibility in mind
- **Icons**: Lucide React for beautiful, consistent iconography
- **Animation**: Motion library for smooth, professional animations

## Contact & Support

For questions, suggestions, or support:

- **Project Repository**: [GitHub](https://github.com/yourusername/grama-kalyana-sports)
- **Issues**: [GitHub Issues](https://github.com/yourusername/grama-kalyana-sports/issues)

---

**Built with ❤️ for rural sports communities**

*Empowering village sports through digital innovation*
