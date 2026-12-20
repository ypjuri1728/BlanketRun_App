# BlanketRun – Frontend

## Overview

BlanketRun is a social-impact platform designed to connect clothing donors with shelters and NGOs that need essential winter supplies, such as blankets and jackets.

The frontend provides an interface for users to explore donations, manage available stock, view pickup requests, and access AI-assisted matching features.

## Features

- **Dashboard:** View platform activity and key information.
- **Authentication:** Login and registration interfaces.
- **Donation & Stock Management:** View and manage available donation stock.
- **Pickup Management:** Browse pickup opportunities and claim pickups.
- **Shelter Discovery:** Explore shelter information.
- **AI-Assisted Features:** Request parsing, match suggestions, match explanations, and insights.
- **Responsive UI:** Organized interface with reusable React components.

## Tech Stack

- React
- JavaScript
- Vite
- HTML5
- CSS3
- REST API integration

## Project Structure

```text
frontend/
├── public/
├── src/
│   ├── assets/
│   ├── components/
│   │   ├── ai/
│   │   ├── common/
│   │   ├── layout/
│   │   ├── pickups/
│   │   ├── shelters/
│   │   └── stock/
│   ├── context/
│   ├── data/
│   ├── hooks/
│   ├── pages/
│   ├── services/
│   ├── utils/
│   ├── App.jsx
│   ├── index.css
│   └── main.jsx
├── package.json
└── README.md
```

## Getting Started

### Prerequisites

- Node.js
- npm

### Installation

Clone the repository:

```bash
git clone https://github.com/ypjuri1728/BlanketRun_App.git
```

Navigate to the frontend directory:

```bash
cd BlanketRun_App/frontend
```

Install dependencies:

```bash
npm install
```

### Run the Development Server

```bash
npm run dev
```

Open the local URL displayed in your terminal.

### Build for Production

```bash
npm run build
```

## API Integration

The frontend contains a service layer for communicating with the backend APIs.

Relevant files:

- `src/services/api.js`
- `src/services/authService.js`
- `src/services/mockApi.js`

The application also includes mock data for development and testing.

## Team Project

BlanketRun was developed as a collaborative project for AWS Winter Hacks.

**Project Repository:**  
https://github.com/ypjuri1728/BlanketRun_App

---

*BlanketRun – Connecting generosity with communities in need.*
