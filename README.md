# UB Tools

UB Tools brings small web apps together in a React directory. Browse by task to find a QR code scanner, a weather dashboard, a text-to-speech tool, and other utilities.

![UB Tools preview](./preview.png)

## Available Tools

### Webapps

- **Virtual Herbal Garden** 🌿 - Explore and learn about various herbs and plants
- **Bat Chat** 🦇 - Real-time messaging and communication platform
- **UB QR** 🔲 - QR code generator and scanner
- **PESU Attendance** 📅 - Track and manage attendance records
- **UB Portfolio 2.0** 🧩 - Portfolio showcase website
- **Text to Voice** 🔊 - Convert text to speech with multiple voice options
- **UB Portfolio** 🖼️ - Personal portfolio showcase
- **UB Weather** ⛅ - Real-time weather information and forecasts

### Desktop Applications

- **Screen Recorder Pro** 🎥 - Capture your screen with audio for tutorials and demos
- **File Organizer** 📁 - Automatically sort and organize files in your system
- **Backup Manager** 💾 - Schedule and manage automated backups of important data
- **System Monitor** 📊 - Track CPU, memory, and disk usage in real-time

## Getting Started

1. Install dependencies:
```bash
npm install
```

2. Start the development server:
```bash
npm start
```

3. Open [http://localhost:3000](http://localhost:3000) in your browser

## Adding New Tools

Edit the following files to add new tools:
- `src/data/sites.js` - Add new webapps
- `src/pages/Apps.js` - Add new desktop applications

Each tool object should have:
```javascript
{
  id: 1,
  name: 'Tool Name',
  description: 'Brief description of what it does',
  url: 'https://link-to-tool.com',
  icon: '🎨' // Emoji icon
}
```

## Features

- ⚡ Fast, responsive React interface
- 🌙 Dark-themed, modern UI
- 📱 Mobile-first responsive design
- 🎯 Easy navigation between webapps and applications
- 🔧 Easily extensible tool system
:root {
  --accent: #00d4aa; /* Change to your preferred accent color */
}
```

## Build for Production

```bash
npm run build
```

This creates an optimized build in the `build` folder ready for deployment.
