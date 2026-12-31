# SubFlow — Smart Subscription Tracker

A self-contained **HTML5 / CSS3 / JavaScript** web application for organizing recurring subscriptions, tracking billing schedules, and automating renewal date roll-forwards.

## Features

- **Renewal Workflow (`index.html`)**: Track monthly, quarterly, and yearly services with live countdown badges and a one-click **Mark Paid** action that automatically advances the next billing date.
- **KPI Visibility**: Instant calculations for normalized **Monthly Spend**, **Projected Yearly Spend**, **Active Services**, **Due Within 7 Days**, and **Paused** items.
- **Category Spend Breakdown**: Built-in pure CSS bar chart showing monthly normalized cost per category with zero external library dependencies.
- **Full CRUD & Persistence**: Add, edit, pause/resume, delete, search, filter, and sort records with automatic browser `localStorage` persistence and an audit log.
- **CSV Export**: Export your entire subscription schedule to `subflow_subscriptions.csv` with one click.

## GitHub Pages Deployment

1. Extract the zip and push to your repository's `main` branch.
2. Open **Settings → Pages → Build and deployment → Source: GitHub Actions**.
3. The included `.github/workflows/deploy.yml` publishes `index.html` automatically.
