# Homepage

My personal portfolio homepage, built with vanilla JavaScript, HTML and CSS following The Odin Project's Advanced HTML and CSS course. It introduces who I am and showcases the projects I have built so far, with a live demo and source link for each one.

**Live demo:**
https://katusyo.github.io/homepage/

## Features

- About section with a short introduction and photo
- Project cards for eight projects -- Battleship, Knights Travails, Gundam Card Game Tracker, Weather, Todo List, Restaurant Page, Library and Tic Tac Toe, a short description,and links to the live demo and the GitHub repository
- Contact section with email, GitHub and LinkedIn links
- Fully responsive layout that adapts from two columns to one, and the about and contact sections stack vertically

## Built with

- JavaScript (ES modules)
- Webpack 5 (html-loader, css-loader, asset modules for images)
- HTML and CSS (CSS Grid, Flexbox, media queries)

## How it Works

This project started as a fork of my earlier admin project. I first refined the dashboard's responsiveness -- fluid cards, media queries at 1024px, 768px and 480px -- the reused that foundation to build the homepage as a single-column layout with a header, about, projects and contact section. Images are bundled through webpack, so every preview screenshot and icon is resolved and hashed at build time.

## Run it locally

```bash
git clone
https://github.com/Katusyo/homepage.git
cd homepage
npm install
npm start
```

`npm start` runs the webpack dev server. To create the production bundle in ` dist/`, run `npm run build`.

## What I learned

- Designing a layout that stays readable at any viewport width, from 320px phones to wide desktop monitors
- Using CSS Grid with `minmax()` and the media queries so cards reflow instead of overflowing
- Cropping images deliberately with `aspect-ratio` and `object-fit` so screenshots of different sizes line up in a tidy grid
- Debugging webpack build errors --
`--stats-children` shows exactly which file a child compilation could not resolve

## About

Built as part of The Odin Project's Advanced HTML and CSS course (Homepage project). I am a Tokyo-based teacher by day, studying for the JLPT N2 and changing careers into software development.
