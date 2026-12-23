# Ivan Oleynik

**Full Stack Developer** · Israel · [LinkedIn](https://www.linkedin.com/in/ivan-oleynik-407514456/)

I build React interfaces and Node.js APIs with TypeScript. I'm looking for a junior role in full-stack, frontend or backend development.

<p align="center">
  <a href="https://account-management-ivan.onrender.com/"><img width="264" src="assets/account-management.png" alt="Try the Account Management demo built with React and Node.js"></a>
  <a href="https://github.com/IvanOleinick/IvanOleinick/blob/main/PetCare_Case_Study.md"><img width="264" src="assets/pet-care.png" alt="Read about my work with Express and AWS on the Pet Care team project"></a>
  <a href="https://ivanoleinick.github.io/weather/"><img width="264" src="assets/weather.png" alt="Open the Weather App demo built with React and TypeScript"></a>
</p>

## [Pet Care & Boarding Platform](https://github.com/IvanOleinick/IvanOleinick/blob/main/PetCare_Case_Study.md)

**Team project · Backend Developer · July–August 2026**

Our team built a platform for pet owners to book stays and for hotel staff to manage daily care. I worked primarily on the Express gateway connecting the React app to Java services on AWS Lambda.

- **Bookings** — I connected the React calendar to the API and extended the Java cancellation logic. A failed booking request keeps the owner's draft ready to edit.
- **Access control** — I implemented six care-task endpoints and restricted each owner's history to completed tasks for their own bookings.
- **Delivery** — I documented 34 API operations with OpenAPI and Swagger UI. I used GitHub Actions to test the gateway and deploy it to Amazon ECS on Fargate.

[Read my case study](https://github.com/IvanOleinick/IvanOleinick/blob/main/PetCare_Case_Study.md) · The team repository is private.

## Public projects

### [Account Management App](https://github.com/IvanOleinick/accounting-monorepo)

**React · TypeScript · Redux Toolkit · Express · MongoDB**

[Open the live demo](https://account-management-ivan.onrender.com/) and select **Try demo** to edit a sample profile. Each browser gets its own profile for 30 minutes. The server may take a minute to wake up.

I replaced browser-stored login credentials with server-side sessions and connected form validation to API responses. With AI assistance, I added [68 Jest tests](https://github.com/IvanOleinick/accounting-monorepo/tree/main/backend/qa) and [45 HTTP checks](https://github.com/IvanOleinick/accounting-monorepo/blob/main/backend/qa/live.mjs) against a temporary MongoDB database.

### [Weather App](https://github.com/IvanOleinick/weather)

**React · TypeScript · RTK Query · Open-Meteo**

[Open the live demo](https://ivanoleinick.github.io/weather/) and search for a city to see the current weather and local sunset time.

I built a responsive city search that caches results, refreshes them when the tab regains focus and shows sunset in the selected city's time zone. [The tests](https://github.com/IvanOleinick/weather/blob/main/tests/weather.test.mjs) cover network errors, cache reuse and polar nights.
