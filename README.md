# Food Track (app)

<p align="center">
  <img src="docs/media/photo-to-estimate.gif" alt="Logging breakfast from a photo: the AI identifies each item, estimates portions and nutrition, and the user reviews before saving" width="300">
</p>

A food diary for tracking calories, macros, water and weight. Snap a photo of the plate or describe the meal, AI estimates the nutrition, and you review every item before it's saved. You can also search foods and drinks across TACO (the Brazilian food composition table) and Open Food Facts, or create your own custom foods.

This is the mobile app. The backend lives in [food-tracker-api](https://github.com/V1ctorBarbosa/food-tracker-api).

> **v1, not public yet.** I'm still validating the core assumptions and the usability before opening it up.

## Features

- **Four ways to log a meal:** photo or description (both AI-powered), food search, and custom foods.
- **Human review of every AI estimate:** each item can be included, removed or adjusted before saving, and stays editable afterwards.
- **Daily dashboard:** calories, protein, carbs, fat, water and weight against your own goals.
- **Goals set at onboarding,** editable anytime from the profile.
- **Progress charts** over custom date ranges.
- **Light and dark themes,** built from a single palette.
- **Google sign-in.**
- The interface is in Brazilian Portuguese; the code is in English.

## Stack

- React Native with Expo and Expo Router, in TypeScript
- TanStack Query for server state
- React Hook Form with Zod for forms and validation
- NativeWind for styling, Reanimated for animations
- Firebase Authentication with Google Sign-In
- Jest and React Native Testing Library

## Architecture

The code follows [Feature-Sliced Design](https://feature-sliced.design/), organized by slice rather than by technical layer:

```
src/
  app/        routes (Expo Router), kept thin: each one renders a page
  pages/      one folder per screen
  features/   user actions: meal estimate, custom food form, theme, delete account
  entities/   domain concepts: meal, food, profile, water entry, weight entry, session
  shared/     API client, config, UI kit and small utilities
```

A few decisions behind it:

- **Pages stay focused on rendering.** Anything derived from data (totals, deltas, labels, what's pending next) lives in a colocated `model/` file as plain functions with their own unit tests.
- **Third-party SDKs sit behind interfaces.** Authentication goes through an `AuthGateway` port with a Firebase adapter, and the HTTP client asks that port for the token, so swapping the provider means writing one new adapter.
- **Photos never pass through the API.** The app resizes them and uploads straight to private storage through a short-lived signed URL, then sends only the reference.
- **One palette, two themes.** Every color comes from a single light/dark source read through a `useTheme()` hook, never hardcoded in components.
- **Nothing just pops.** Elements that appear or disappear animate in and out.

## Running locally

Requires Node.js and the [API](https://github.com/V1ctorBarbosa/food-tracker-api) running locally.

```bash
npm install
npx expo start
```

In development the app reaches the API on the same machine (web) or on the host serving the Metro bundle (device). To point it at another backend, set `EXPO_PUBLIC_API_BASE_URL`.

```bash
npm test
```

## License

See [LICENSE](LICENSE).
