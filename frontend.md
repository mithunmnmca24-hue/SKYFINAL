# Frontend Viva Answers

Short and simple answers for this project.

## Basic Frontend Questions

**1) Which frontend technology did you use?**  
I used **React with Vite**, along with **React Router**, **Bootstrap**, and **fetch API**.

**2) Why did you choose this framework?**  
React is fast, component-based, and easy to maintain. Vite gives a very quick dev/build experience.

**3) Explain the folder structure of your frontend project.**  
- `src/components` → reusable UI parts like `Header`, `Footer`, `FormInput`
- `src/pages` → screen-level pages like `Login`, `Register`, `Booking`
- `src/utils` → API helpers and shared logic
- `src/styles` → CSS files
- `src/__tests__` → frontend tests

**4) What is the role of components in frontend?**  
Components split the UI into small reusable pieces, which makes the code cleaner and easier to manage.

**5) Difference between state and props?**  
- **State** is internal data managed by a component.
- **Props** are inputs passed from parent to child.

**6) What is routing in frontend?**  
Routing means moving between pages without reloading the full app. We use `react-router-dom` for this.

**7) How does frontend communicate with backend?**  
The frontend sends HTTP requests to backend APIs using `fetch` and receives JSON responses.

## API & Integration Questions

**8) How did you connect frontend with backend APIs?**  
By calling backend endpoints from utility files and pages. For example, login and booking screens call auth and booking APIs.

**9) Which library did you use for API calls?**  
This project mainly uses **fetch**. `axios` is also available in `package.json`, but the current implementation uses `fetch`.

**10) What is REST API?**  
REST API is a web service style where resources are accessed using standard HTTP methods like GET, POST, PUT, and DELETE.

**11) How do you handle API errors in UI?**  
I check `response.ok`, show a user-friendly message, and display toasts or inline error messages.

**12) How do you display backend data on frontend?**  
I fetch the data, store it in React state, and render it using components and lists.

**13) What happens when backend server is down?**  
The UI shows an error message or fallback content. In login/register flow, the app also tries a fallback URL.

**14) How do you test API responses?**  
Using frontend tests and by mocking API calls. In this project, tests are written with **Vitest** and **React Testing Library**.

## Authentication & Security Questions

**15) How is login implemented?**  
The login form sends email/phone/username and password to the auth API. If login is successful, the token and user details are stored.

```jsx
const response = await fetch(AUTH_LOGIN_URL, {
	method: 'POST',
	headers: { 'Content-Type': 'application/json' },
	body: JSON.stringify({ identifier, password })
})

if (data?.token) {
	localStorage.setItem('skyline_user_token', data.token)
	sessionStorage.setItem('skyline_user_token', data.token)
}
```

**16) Where do you store JWT token?**  
The token is stored in **localStorage** and **sessionStorage**.

**17) What is session management?**  
It means tracking the logged-in user across pages using stored login data like token and user ID.

**18) How do you protect private pages/routes?**  
Protected routes check whether the user is authenticated before allowing access.

```jsx
function ProtectedAdminRoute({ children }) {
	const isAdminAuthenticated = sessionStorage.getItem('skyline_admin_auth') === 'true'
	return isAdminAuthenticated ? children : <Navigate to="/admin/login" replace />
}
```

**19) What is CORS?**  
CORS is a browser security rule that controls whether a frontend can call a backend on another origin.

**20) Why should passwords never be stored in frontend?**  
Because frontend storage is not secure enough. Passwords should only be sent securely to the backend, never saved in plain text.

## UI/UX Questions

**21) How did you design the UI?**  
I used a clean travel-themed layout with reusable components, Bootstrap styles, and custom CSS.

**22) Is your application responsive?**  
Yes. The UI uses Bootstrap grid and responsive CSS so it works on mobile, tablet, and desktop.

**23) Which CSS framework did you use?**  
I used **Bootstrap 5**.

**24) How did you improve user experience?**  
By adding validation, helpful messages, loading states, toast alerts, and smooth navigation.

**25) How do you show loading indicators/spinners?**  
I show a spinner while API calls are running.

## React-Specific Questions

**26) What is React?**  
React is a JavaScript library for building user interfaces using reusable components.

**27) What are hooks?**  
Hooks are functions like `useState` and `useEffect` that let functional components use state and lifecycle features.

**28) Explain `useState`.**  
`useState` is used to store and update local component data.

**29) Explain `useEffect`.**  
`useEffect` is used for side effects like API calls, timers, and cleanup work.

**30) What is component lifecycle?**  
It is the process of mounting, updating, and unmounting a component.

**31) Difference between functional and class components?**  
Functional components are simpler and use hooks. Class components use lifecycle methods and `this`.

**32) What is virtual DOM?**  
It is a lightweight copy of the real DOM that React updates first for better performance.

**33) Why is `key` used in lists?**  
`key` helps React identify list items correctly during re-rendering.

**34) What is prop drilling?**  
Prop drilling means passing data through many nested components.

**35) What is Context API?**  
Context API is used to share data globally without passing props through every level.

## Project-Based Questions

**36) Which frontend screens/pages did you develop?**  
Home, Search Flights, Flight Details, Booking, Confirmation, Reservations, Login, Register, and Admin pages.

**37) What challenges did you face in frontend?**  
API error handling, auth flow, responsive UI, and managing booking data smoothly.

**38) How did frontend interact with microservices?**  
It called the API gateway and backend service endpoints for auth, flights, bookings, and admin actions.

**39) How did you validate forms?**  
Using client-side checks like required fields, email format, password strength, and phone format.

**40) How did you handle booking/payment UI?**  
With step-by-step forms, validation, and clear success/error feedback.

**41) How did you manage frontend errors?**  
With inline errors, toast messages, and fallback API handling.

**42) Which part of frontend was most difficult?**  
The login/booking integration and keeping the UI consistent across multiple screens.

## Advanced Questions

**43) What is lazy loading?**  
Lazy loading means loading only the required code or data when needed.

**44) What is state management?**  
It is the way of storing and updating application data across components.

**45) Difference between client-side and server-side rendering?**  
Client-side rendering happens in the browser. Server-side rendering happens on the server before the page reaches the browser.

**46) What is caching in frontend?**  
Caching stores data temporarily so pages can load faster and reduce repeated API calls.

**47) How do you optimize frontend performance?**  
By using reusable components, avoiding unnecessary re-renders, and keeping API calls efficient.

**48) What are reusable components?**  
Reusable components are common UI parts used in multiple places, like `FormInput`, `Header`, and `Footer`.

## Mentor May Ask Practically

**49) Show me API integration code.**  
The project uses `fetch` in pages like `Login.jsx`, `Register.jsx`, and `bookingApi.js`.

**50) How does login flow work?**  
User enters credentials → frontend calls auth API → token is returned → token is stored → user is redirected.

**51) Show routing implementation.**  
Routing is in `src/App.jsx` using `Routes` and `Route`.

**52) How are forms validated?**  
With simple client-side validation before sending data to the server.

**53) How does frontend call booking service?**  
`bookingApi.js` sends requests to `/bookings` and related endpoints with the JWT token in headers.

**54) How is token sent in requests?**  
It is sent in the `Authorization` header as a Bearer token.

```jsx
headers: {
	'Content-Type': 'application/json',
	'Authorization': `Bearer ${getAuthToken()}`
}
```

## One-line project summary

This frontend is a **React + Vite** application for a flight booking system, built with **Bootstrap**, **React Router**, **fetch API**, and **JWT-based auth handling**.
