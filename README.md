# Quotes-Listing-Application

A React app that lists quotes fetched from FreeAPI.

## Live Link

https://react-quotes-listing.vercel.app/

## Tech stack

React 19, Vite, Fetch API, FreeAPI

## Features

- Lists up to 10 quotes matching "human"
- Author name and initials
- Date added and tags
- Loading state

## How it works

1. `useEffect` fetches the quotes when the page loads.
2. The result is stored with `useState`.
3. `map()` creates a `Quote` card for each item, with a unique `key`.

## Run locally

You need Node.js 22.13+ and pnpm.

```bash
git clone [https://github.com/HiteshChoudhary4554/Quotes-Listing-Application.git](https://github.com/HiteshChoudhary4554/Quotes-Listing-Application.git)
cd Quotes-Listing-Application
pnpm install
pnpm dev
