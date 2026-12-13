# YouTube Clone

A modern YouTube-inspired video platform built with **Next.js, React, and Ant Design**. It supports video discovery, search, category feeds, watch pages, and local user interactions.

**Live demo:** https://vaibhav-youtube-app.netlify.app/

![YouTube clone interface](https://user-images.githubusercontent.com/98808183/172435563-a5851395-41a5-4a3f-acf9-de5d51b40279.png)

## Features

- Search YouTube videos with live API results
- Browse trending and category-based video feeds
- Watch videos and view channel, statistics, and comments
- Explore dedicated Shorts, Gaming, Music, News, Learning, and Sports pages
- Save liked videos and watch history in local storage
- Use watch-later and playlist views
- Sign up and log in with a browser-local authentication flow
- Switch between light and dark themes
- Responsive desktop and mobile navigation

## Tech Stack

- Next.js 16
- React 19
- Ant Design and Ant Design Icons
- SWR
- YouTube Data API v3
- Netlify

## Getting Started

### Prerequisites

- Node.js 18 or newer
- npm
- A YouTube Data API v3 key

### Installation

```bash
git clone https://github.com/mvaibhav131/YouTube.git
cd YouTube
npm install
```

### Environment Variables

Create a `.env.local` file in the project root:

```env
YOUTUBE_API_KEY=your_youtube_data_api_key
```

The API key is used only by the server-side proxy at `/api/yt` and is not exposed to the browser.

### Run Locally

```bash
npm run dev
```

Open http://localhost:3000 in your browser.

## Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the local development server |
| `npm run build` | Create an optimized production build |
| `npm start` | Run the production build |
| `npm run lint` | Run the Next.js linter |

## Project Structure

```text
components/       Reusable UI components
lib/              API, storage, theme, and utility helpers
pages/            Next.js routes and API proxy
public/           Static assets
styles/           Global and component styles
```

## Deployment

The project is configured for Netlify. Add `YOUTUBE_API_KEY` to the Netlify environment variables before deploying.

## License

This project is available for educational and personal use.
