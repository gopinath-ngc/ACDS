# AI Co-Pilot Driver Safety (ACDS)

AI-powered driver safety assistant that monitors driver behavior in real-time to prevent accidents caused by drowsiness or distraction.

## Features
- **Real-time Monitoring**: Uses webcam feed to analyze driver status.
- **Drowsiness Detection**: Monitors Eye Aspect Ratio (EAR) to detect signs of fatigue.
- **Distraction Detection**: Tracks head yaw and pitch to ensure the driver is focused on the road.
- **Instant Alerts**: Visual and audio warnings when unsafe behavior is detected.
- **Historical Data**: Dashboard showing trends and past alerts.

## Tech Stack
- **Frontend**: React + TypeScript + Vite
- **Desktop**: Electron
- **Styling**: Tailwind CSS
- **Visualization**: Recharts
- **Icons**: Lucide React

## Getting Started

### Prerequisites
- Node.js (v18+)
- Git

### Installation
1. Clone the repository:
   ```bash
   git clone https://github.com/gopinath-ngc/ACDS.git
   ```
2. Navigate to the project folder:
   ```bash
   cd ACDS/my-app
   ```
3. Install dependencies:
   ```bash
   npm install
   ```
4. Start the development environment:
   ```bash
   npm run electron:dev
   ```

## Development
To run the web version only:
```bash
npm run dev
```

To package the Electron app:
```bash
npm run electron:package
```
