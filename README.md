# Guitar Practice Session Logger

A simple, mobile-friendly web application for tracking guitar practice sessions with progress visualization.

## Features

- **Session Logging**: Quick entry of practice duration (15-180 minutes), technique focus, and optional notes
- **Streak Tracking**: Visual streak counter to motivate consistent practice
- **Progress Charts**: 30-day practice frequency and technique distribution visualization
- **Practice History**: Chronological list of all sessions with editing capabilities
- **Local Storage**: All data stored locally in browser - no accounts or cloud services required
- **Mobile Optimized**: Touch-friendly interface designed for phone and tablet use

## Usage

1. **Log a Session**:
   - Use the duration slider to set practice time
   - Select technique categories (Chords, Scales, Strumming, etc.)
   - Add optional notes about what you practiced
   - Save to log the session

2. **View Progress**:
   - Dashboard shows current streak and monthly stats
   - Progress tab displays practice frequency and technique distribution charts
   - History tab lists all sessions with details

3. **Data Management**:
   - Export your data as JSON for backup
   - Clear all data if needed (with confirmation)
   - Data persists across browser sessions

## Technique Categories

- Chords
- Scales
- Strumming Patterns
- Fingerpicking
- Barre Chords
- Lead Guitar
- Rhythm Guitar
- Song Learning

## Browser Support

Works on all modern browsers including:
- Chrome (mobile & desktop)
- Safari (iOS & macOS)
- Firefox
- Edge

## Setup

No setup required! Simply open `index.html` in any web browser. The app works entirely offline after the initial load.

## Technical Details

- **Frontend**: Vanilla JavaScript (ES6+)
- **Styling**: Tailwind CSS
- **Charts**: Chart.js
- **Storage**: Browser localStorage
- **Build**: Single HTML file - no build process needed

## Design

The app uses a warm, guitar-inspired color palette:
- Deep guitar wood brown (#8B4513)
- Warm amber (#D2691E)
- String gold (#FFD700)
- Warm cream background (#FFF8DC)

## Data Format

Session data is stored as JSON in localStorage with this structure:

```json
{
  "id": 1647834567890,
  "date": 1647834567890,
  "duration": 45,
  "techniques": ["Chords", "Strumming Patterns"],
  "notes": "Worked on G-C-D progression",
  "dateString": "3/19/2026"
}
```

## Development

The app is contained in a single HTML file for simplicity. To modify:

1. Edit `index.html` directly
2. Test in browser
3. No build process required

Key JavaScript classes:
- `SessionStorage`: Manages localStorage operations
- `ChartManager`: Handles Chart.js visualization
- `UIManager`: Coordinates user interface updates

Enjoy tracking your guitar practice! 🎸