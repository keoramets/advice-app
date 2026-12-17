# Advice generator

[View live site](https://keoramets.github.io/advice-app/) · [Portfolio](https://keoramets.github.io/julius-portfolio-website/)

A single-card app that retrieves a short piece of advice and its reference number from the Advice Slip API.

[![Advice generator homepage](https://raw.githubusercontent.com/keoramets/julius-portfolio-website/bf85e342d9e8867324977ae8ba4236f391b25b3c/docs/previews/advice-app.jpg)](https://keoramets.github.io/advice-app/)

## Try it

Select the dice button to request another result. The service can briefly cache responses, so consecutive requests may return the same advice.

## Implementation

[app.js](app.js) fetches JSON when the page loads and on button clicks, then updates the card in place. The demo needs an internet connection.

I built this as a [Frontend Mentor challenge](https://www.frontendmentor.io/challenges/advice-generator-app-QdUG-13db). The challenge supplied the design brief and assets.

## Run locally

From the repository root, run `python -m http.server 8000` with Python 3 and open [localhost:8000](http://localhost:8000/).
