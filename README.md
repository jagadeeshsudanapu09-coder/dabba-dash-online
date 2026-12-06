# DabbaDash — Real-Time Food Delivery Web App

A full-stack real-time food delivery application built with **React + TypeScript + Vite** and an **Express + WebSocket (`ws`)** backend server.

## Real-Time Features
- **Live WebSocket Sync (`/ws`)**: Instant synchronization across all connected tabs/clients (Customer, Kitchen Admin, and Rider App) with automatic reconnect and live online presence count.
- **Customer Ordering & Live Tracking**: Browse restaurants & dishes, place live orders, watch 6-stage progress, live ETA countdown, and an interactive **Live GPS Map** showing rider movement in real time.
- **Kitchen & Operations Dashboard**: Receive incoming orders instantaneously, advance stages, assign riders, monitor a live event feed, or toggle **Auto-Pilot Kitchen** for hands-free live simulation.
- **Rider App Console**: Claim deliveries, start live GPS telemetry, adjust GPS progress or toggle auto-move, and mark orders delivered.
- **Live Order Chat**: Real-time messaging between Customer, Kitchen, and Rider on any order.
- **Persistent JSON Store**: Orders and live activity persist in `server/data/store.json`.

## Run Locally
```bash
npm install
npm run dev
```
- Frontend dev server: `http://localhost:5173` (proxies `/api` and `/ws` to `http://localhost:3001`)

## Production Build & Single-Server Start
```bash
npm run build
npm start
```
- Serves the built React app, REST API (`/api/*`), and WebSocket server (`/ws`) together on `http://localhost:3001`.
