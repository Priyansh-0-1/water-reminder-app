# Water Reminder App

A small React app for tracking how many glasses of water you have drunk. Press **Log Water Intake** each time you finish a glass and the counter keeps your running total.

## Features

- One-tap logging of each glass of water
- Running total of glasses drunk

The count is kept in component state only, so it resets when the page reloads, and there are no scheduled reminders or notifications yet.

## Built with

- React 17 (Create React App / `react-scripts` 4)
- Tailwind CSS utility classes for styling

## Project structure

```text
water-reminder-app/
├── public/
│   └── index.html
└── src/
    ├── index.js                  App entry point
    ├── App.js                    Page layout
    └── components/
        ├── Header.js
        ├── WaterReminder.js      Counter and log button
        └── Footer.js
```

## Run it locally

```bash
git clone https://github.com/Priyansh-0-1/water-reminder-app.git
cd water-reminder-app
npm install
npm start
```

The app runs at `http://localhost:3000`.

Other scripts:

```bash
npm test        # run tests
npm run build   # production build
```

## Author

Priyansh Liya — [Priyansh-0-1](https://github.com/Priyansh-0-1)
