# MausamTrekk

**A weather companion for trekkers and travellers: check live conditions and the 5-day outlook for any destination before you set out.**

**Live:** [mausam-trekk.vercel.app](https://mausam-trekk.vercel.app)

![Next.js](https://img.shields.io/badge/Next.js-15-000000?style=flat-square&logo=nextdotjs)
![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black)
![Firebase](https://img.shields.io/badge/Firebase-Auth-FFCA28?style=flat-square&logo=firebase&logoColor=black)
![Tailwind](https://img.shields.io/badge/Tailwind-4-38B2AC?style=flat-square&logo=tailwindcss&logoColor=white)

## Features

- **Destination weather**: search any city for current temperature, humidity, wind and conditions.
- **5-day forecast**: one midday reading per day, so you can plan which day to go.
- **Accounts**: email sign-up and login with Firebase Authentication, shared across pages through a React auth context.
- **AI help assistant**: an in-app chat on the Help page, backed by Google Gemini, answers trip and weather questions.
- **Travel blog and About pages**: content pages built on the App Router.

## Architecture

```
Next.js 15 App Router (React 19, client components)
├── /weather   → OpenWeatherMap: current conditions + 5-day/3-hour forecast
├── /help      → FAQ + Gemini chat assistant
├── /login, /signup → Firebase Auth (authContext provider)
└── /, /about, /Blog → content pages
Deployed on Vercel
```

## Run locally

```bash
npm install
npm run dev     # http://localhost:3000
```

You need an OpenWeatherMap API key, a Google Gemini API key and a Firebase web-app config.

## Stack

Next.js 15 · React 19 · Tailwind CSS 4 · Firebase Auth · OpenWeatherMap API · Google Gemini API · lucide-react · Vercel

---

Built by [Satyam Kumar](https://github.com/Satyamkumar2610) · [LinkedIn](https://www.linkedin.com/in/satyam-kumar-a9886532b/)
