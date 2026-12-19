# Meal Hut — Online Ecommerce Store

![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![Firebase](https://img.shields.io/badge/Firebase-Auth%20%2B%20Hosting-FFCA28?logo=firebase&logoColor=black)
![React Router](https://img.shields.io/badge/React%20Router-6-CA4245?logo=reactrouter&logoColor=white)
![Live](https://img.shields.io/badge/Live-meal--hut.netlify.app-10B981?style=flat-square)

**Live demo:** [meal-hut.netlify.app](https://meal-hut.netlify.app/)

Meal Hut is a responsive food ecommerce demo built with React, Context API, and Firebase. Browse meals by category, read food stories, sign in, manage your basket, and walk through a multi-step delivery and confirmation flow.

## Features

- **Fresh landing page** with hero, service highlights, featured categories, and news.
- **Quick peek sections** — six items from each category on the home page.
- **Category browsing** — breakfast, lunch, dinner, and all meals pages.
- **Meal details** with quantity controls and add-to-cart.
- **Slide-out cart** — review items, adjust quantities, see totals, and continue to checkout.
- **Delivery details & order confirmation** steps.
- **Firebase authentication** — email/password sign up, sign in, and sign out.
- **Protected routes** — checkout pages require a signed-in user.
- **Fully responsive** layout for mobile, tablet, and desktop.

## Screenshots

| Home | Meal details |
| --- | --- |
| ![Home page](./homepage.png) | ![Details page](./detailspage.png) |

| Cart | Checkout |
| --- | --- |
| ![Cart page](./cartpage.png) | ![Checkout page](./checkoutpage.png) |

More screens: `loginpage.png`, `mealpage.png`, `deliverypage.png`.

## Tech stack

| Area | Tools |
| --- | --- |
| UI | React, React Router DOM, React Icons |
| State | React Context API for cart and auth |
| Auth | Firebase Authentication |
| Hosting | Netlify (`meal-hut.netlify.app`) |
| Tooling | Create React App, Firebase CLI (`firebase.json`, `.firebaserc`) |

## Getting started

### 1. Install

```bash
npm install
```

### 2. Add Firebase configuration

Create a Firebase project, enable **Email/Password** authentication, and add a web app. Put the config values in your environment file (for CRA, prefix them with `REACT_APP_`):

```env
REACT_APP_FIREBASE_API_KEY=...
REACT_APP_FIREBASE_AUTH_DOMAIN=your-app.firebaseapp.com
REACT_APP_FIREBASE_PROJECT_ID=your-app
REACT_APP_FIREBASE_STORAGE_BUCKET=your-app.appspot.com
REACT_APP_FIREBASE_MESSAGING_SENDER_ID=...
REACT_APP_FIREBASE_APP_ID=...
```

If your fork stores config in a JS module (see `firebase.manager.js`), update that file instead.

### 3. Run

```bash
npm start
```

Open [http://localhost:3000](http://localhost:3000).

### Build & deploy

```bash
npm run build
npx firebase deploy
```

The project is also configured to build on Netlify.

## Project structure

```text
Online-Ecommerce-Store/
├── public/
├── src/
│   ├── Components/
│   │   ├── Choose/            # Featured categories
│   │   ├── ConfirmPage/       # Order confirmation
│   │   ├── DeliveryDetails/   # Delivery form
│   │   ├── FreshFruits/       # Quick peek sections
│   │   ├── Header/, Footer/, Navbar/
│   │   ├── MealDetails/, Meals/
│   │   ├── News/, Services/
│   │   └── PrivateRoute/      # Auth guard
│   ├── Pages/
│   │   ├── Home/, Cart/, Login/, Signup/
│   ├── utilities/             # Food data + helpers
│   └── images/
├── firebase.json
├── firebase.manager.js
└── package.json
```

## Notes

- Firebase is used for authentication; menu data is bundled locally in `src/utilities/foodInfo.js`.
- This is a front-end demo, so order checkout does not charge a payment provider.
