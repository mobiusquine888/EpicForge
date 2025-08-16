# Gameplay Video Upload Component

A modern React application for uploading and processing gameplay videos with AI-powered commentary and montage creation.

## Features

- **Game Selection**: Choose from 70+ popular games
- **Voice Commentary**: Multiple AI voices in different languages and styles
- **Video Upload**: Drag & drop interface with progress tracking
- **AI Processing**: Automatic highlight detection and montage creation
- **Pricing Tiers**: Free, Premium, and Pro plans with different features
- **Social Sharing**: Direct integration with TikTok, Instagram, YouTube, and Twitter

## Tech Stack

- **Frontend**: React 18 + TypeScript
- **Styling**: Tailwind CSS
- **Icons**: Lucide React
- **Build Tool**: Vite
- **Deployment**: Netlify ready

## Getting Started

### Prerequisites

- Node.js 18+ 
- npm or yarn

### Installation

1. Clone the repository:
```bash
git clone <your-repo-url>
cd <your-repo-name>
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm run dev
```

4. Open [http://localhost:5173](http://localhost:5173) in your browser

### Building for Production

```bash
npm run build
```

The built files will be in the `dist` directory, ready for deployment.

## Deployment to Netlify

1. Build the project: `npm run build`
2. Deploy the `dist` folder to Netlify
3. Or connect your GitHub repository to Netlify for automatic deployments

## Project Structure

```
src/
├── components/
│   ├── VideoUpload.tsx      # Main upload component
│   ├── GameDropdown.tsx     # Game selection dropdown
│   ├── VoiceSelector.tsx    # Voice selection component
│   ├── PricingModal.tsx     # Pricing plans modal
│   └── MontageDisplay.tsx   # Final montage preview
├── App.tsx                  # Main app component
├── main.tsx                 # App entry point
└── index.css               # Global styles
```

## Features Overview

### Video Upload
- Supports MP4 and MOV files up to 500MB
- Real-time upload progress
- Plan-based limitations (Free: 2 videos/month, Premium: 20, Pro: unlimited)

### AI Processing Workflow
1. **Video Analysis**: Detects kills, eliminations, objectives, explosions
2. **Commentary Generation**: Creates engaging sports-style commentary
3. **Text-to-Speech**: Converts commentary to audio with selected voice
4. **Clip Creation**: Creates highlight clips with overlays and captions
5. **Montage Assembly**: Combines clips with transitions, intro, and outro

### Voice Options
- 16 different AI voices
- Multiple languages: English, Spanish, French, German, Japanese, Korean
- Various styles: Sports commentator, analyst, dramatic, casual
- Gender and language filtering

### Pricing Plans
- **Free**: 2 videos/month, 30s montages, basic features
- **Premium**: 20 videos/month, 60s montages, HD export, premium voices
- **Pro**: Unlimited videos, 120s montages, 4K export, all features

## License

MIT License - see LICENSE file for details