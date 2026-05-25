# Welcome to Trowd 🚍

Trowd is an advanced, **GPS-free bus tracking and arrival time estimation platform**. We empower commuters by providing accurate transit ETAs driven by **crowdsourced arrival reports** and **Machine Learning** rather than relying on expensive hardware.

## 🌟 Our Mission
Public transportation shouldn't require complex, expensive hardware tracking to be reliable. Trowd leverages community-driven data and intelligent prediction models to track bus progression, estimate delays, and deliver real-time updates directly to commuters.

## 🏗 Architecture Overview

Our platform is divided into two primary directories:

- [**Backend (`/backend`)**](./backend): A Node.js & Express server featuring real-time WebSocket communication (Socket.io), ML-powered ETA predictions, and robust data management with PostgreSQL and Redis.
- [**Frontend (`/frontend`)**](./frontend): A modern, responsive React web application built with Vite, utilizing Leaflet for live mapping and Shadcn UI for a sleek user experience.

## ✨ Key Features
- **GPS-Free Tracking**: Tracks bus progression by confirmed arrival checkpoints.
- **Crowdsourced Validation**: Users report arrivals; the system validates credibility and consensus.
- **ML-Powered ETAs**: Combines scheduled times, historical segment travel data, and real-time checkpoint freshness to predict accurate ETAs.
- **Real-Time Updates**: Instant map and ETA updates powered by WebSockets.

## 🚀 Getting Started

To get the full system up and running, follow the instructions in our repository-specific READMEs:

- [Backend Setup Guide](./backend/README.md)
- [Frontend Setup Guide](./frontend/README.md)
