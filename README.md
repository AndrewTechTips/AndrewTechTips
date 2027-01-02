<p>
<a href="https://andrewtechtips.github.io/Portfolio-Website/">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="assets/header-still.webp" />
    <img src="assets/header.webp" width="100%" alt="Andrei Condrea, full-stack developer in Constanța. Beside the name, a relief map made of small beads turns into a phone, a camera, a heartbeat on paper and a house on an island." />
  </picture>
</a>
</p>

I study computer science in Constanța, Romania, and I build full-stack apps, from the database to the screen. Then I keep them running, which has taught me more than building them.

Lately I have been moving towards machine learning. I started with two projects: Foreshake, which listens to earthquakes, and my thesis, which reads heartbeats printed on paper. I like that I can be sure of an idea, measure it, and find out I was wrong.

**I’m looking for a junior full-stack role or an internship.** If there is some machine learning in it, even better. You can write to me at [condrea.andrey777@gmail.com](mailto:condrea.andrey777@gmail.com) or find me on [LinkedIn](https://linkedin.com/in/andrei-condrea-b32148346).

My [portfolio](https://andrewtechtips.github.io/Portfolio-Website/) has the longer story of these projects, with things you can try yourself.

## Projects

<a href="https://andrewtechtips.github.io/Portfolio-Website/#leadlens"><img align="left" width="46%" src="assets/leadlens.webp" alt="A red heartbeat on ECG paper" /></a>

### LeadLens

My bachelor’s thesis. Once an ECG is printed, it stops being data and becomes a picture. LeadLens starts from a phone photo of that paper and recovers the signal.

What I do with the signal afterwards is the part I like most, and I’ll write about it once I’ve defended the thesis.

[LeadLens in my portfolio](https://andrewtechtips.github.io/Portfolio-Website/#leadlens)

<br clear="all" /><br />

<a href="https://andrewtechtips.github.io/Portfolio-Website/foreshake/"><img align="right" width="46%" src="assets/foreshake.webp" alt="A relief map of Romania on a brass medal" /></a>

### Foreshake

An earthquake sends a weak wave first. The one that does the damage comes seconds later. Foreshake listens to the first five seconds and estimates how hard each place will shake.

I trained it on four other regions and tested it on Romania, which it had never seen. It was clearly better than the classical method.

[How I built Foreshake](https://andrewtechtips.github.io/Portfolio-Website/foreshake/) &emsp; [Open the site](https://andrewtechtips.github.io/foreshake/) &emsp; [Foreshake code](https://github.com/AndrewTechTips/foreshake)

<br clear="all" /><br />

<a href="https://andrewtechtips.github.io/Portfolio-Website/iron-log/"><img align="left" width="46%" src="assets/iron-log.webp" alt="A phone with the calories of a day on its screen" /></a>

### Iron Log

Take a photo of your plate and get the calories and macros of everything on it.

I used to look each ingredient up in a nutrition database. On twenty real meal descriptions that was typically off by 16.5%. The model alone was off by 2.6%, so I switched the database off.

[How I built Iron Log](https://andrewtechtips.github.io/Portfolio-Website/iron-log/) &emsp; [Iron Log code](https://github.com/AndrewTechTips/calorie-tracker)

<br clear="all" /><br />

<a href="https://andrewtechtips.github.io/Portfolio-Website/iot-vision-hub/"><img align="right" width="46%" src="assets/iot-vision-hub.webp" alt="A white security camera" /></a>

### IoT Vision Hub

It watches the cameras you already own, finds the people in the picture, and sends an alert to your phone when somebody stays too long at the door. The video never has to leave your network.

It started as a small script that could email me five photos because one person walked past.

[How I built the hub](https://andrewtechtips.github.io/Portfolio-Website/iot-vision-hub/) &emsp; [Live demo](https://andrewtechtips.github.io/iot-vision-hub/) &emsp; [Hub code](https://github.com/AndrewTechTips/iot-vision-hub)

<br clear="all" /><br />

<a href="https://andrewtechtips.github.io/Portfolio-Website/reliable-udp/"><img align="left" width="46%" src="assets/reliable-udp.webp" alt="Two servers with packets flying between them" /></a>

### Reliable UDP

UDP sends packets and never checks if they arrived. I wrote the part that does, in plain Python. It notices what got lost, sends it again and slows down when the network is full.

Then I raced it against the TCP in Linux. On a slow link TCP still wins, 9.38 Mbit/s to my 7.25.

[How I built Reliable UDP](https://andrewtechtips.github.io/Portfolio-Website/reliable-udp/) &emsp; [Reliable UDP code](https://github.com/AndrewTechTips/reliable-udp-transport)

<br clear="all" /><br />

<a href="https://andrewtechtips.github.io/isla-blanca/"><img align="right" width="46%" src="assets/isla-blanca.webp" alt="A white house with palm trees on a small island" /></a>

### Isla Blanca

A booking site for a small resort in Ibiza that doesn’t exist, with a 360° walk through the villa and a price that changes as you add to your stay.

Two people can press Book in the same second. I didn’t want to trust my own code with that, so the database refuses to sell a night twice.

[Visit the site](https://andrewtechtips.github.io/isla-blanca/) &emsp; [Isla Blanca code](https://github.com/AndrewTechTips/isla-blanca)

<br clear="all" /><br />

## Smaller projects

- [Commons](https://github.com/AndrewTechTips/social-feed-application), a small social site where you can read, post, comment and vote ([open Commons](https://andrewtechtips.github.io/social-feed-application/))
- [TCP congestion lab](https://github.com/AndrewTechTips/tcp-congestion-lab), where six protocols send data through the same bad router and you see every packet it drops
- [ODE Solver](https://github.com/AndrewTechTips/Project_Calcul_Numeric), where you type a differential equation and compare three numerical methods with the exact answer, made with two classmates ([open the solver](https://numerical-flow.streamlit.app/))

## How I got here

My first page was [a list of recipes](https://github.com/AndrewTechTips/odin-recipes), in October 2025. Most of what I made after it is public too, so you can follow the whole way:

- **Until April 2026:** HTML, CSS and JavaScript with The Odin Project, from the recipes to [a game of Battleship](https://github.com/AndrewTechTips/Project-BattleShip), with a [hash map](https://github.com/AndrewTechTips/HashMap-Implementation) and other data structures along the way.
- **Spring 2026:** Python, from small scripts to desktop and web apps. In May I started [IoT Vision Hub](https://github.com/AndrewTechTips/iot-vision-hub).
- **Summer 2026:** Flask, Django, then FastAPI with a real database behind it, in [Commons](https://github.com/AndrewTechTips/social-feed-application) and [Iron Log](https://github.com/AndrewTechTips/calorie-tracker).
- **Autumn 2026:** [Isla Blanca](https://github.com/AndrewTechTips/isla-blanca), and how networks work underneath, in [Reliable UDP](https://github.com/AndrewTechTips/reliable-udp-transport).
- **December 2026:** a model trained on real earthquakes, in [Foreshake](https://github.com/AndrewTechTips/foreshake).

All of them are in the [repositories](https://github.com/AndrewTechTips?tab=repositories).

## What I work with

Python, FastAPI and PostgreSQL on the server. TypeScript and React in the browser, or plain JavaScript when that is enough. PyTorch for the models. Docker and GitHub Actions to ship it, pytest and Playwright to test it.

Certificates: CS50’s Introduction to Programming with Python (Harvard), React with TypeScript (Total TypeScript), Data or Specimens Only Research (CITI Program) and English B2 (Cambridge).

<br />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/AndrewTechTips/AndrewTechTips/output/github-contribution-grid-snake-dark.svg" />
  <img width="100%" src="https://raw.githubusercontent.com/AndrewTechTips/AndrewTechTips/output/github-contribution-grid-snake.svg" alt="A snake eating my contributions of the last year" />
</picture>
