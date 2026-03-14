# OAuth2 Frontend Integration Guide

This guide details exactly how the frontend team should integrate with our Spring Boot OAuth2 implementation. 

---

## 🏗️ 1. Architecture Overview

Our backend handles the complex OAuth2 handshake securely. The frontend **does not** communicate directly with Google or deal with OAuth Client Secrets. 

Instead, the frontend follows a simple two-step flow:
1. **Redirect**: Send the user to the backend login URL.
2. **Callback**: The backend successfully authenticates, generates a JWT token, and redirects back to the frontend with the token in the URL.

---

## 🚪 2. Triggering the Login Flow

To initiate the login, the frontend just needs to redirect the browser to the backend authorization endpoint.

**Do NOT use `fetch()` or `axios` for this step.** It must be a full page redirect or an `<a>` tag so Google can render its login screen.

```javascript
// Example React / Vue / Vanilla JS
const loginWithGoogle = () => {
  // Redirect to the Spring Boot Backend Endpoint
  window.location.href = "https://service-provider-latest-2.onrender.com/oauth2/authorization/google";
}
```

---

## 📥 3. Handling the Callback & Token

After the user successfully logs into Google, the backend will immediately redirect them back to the frontend.

**The Redirect URL:** `http://localhost:3000/oauth-success` *(or whatever frontend route we configure in the backend).*

The JWT Token will be appended as a URL query parameter:
`http://localhost:3000/oauth-success?token=eyJhbGciOiJIUz...`

**The Frontend must capture this token and store it.**

### Example React Implementation (e.g., in `OAuthSuccess.jsx`)
```jsx
import { useEffect } from 'react';
import { useNavigate, useSearchParams } from 'react-router-dom';

const OAuthSuccess = () => {
  const [searchParams] = useSearchParams();
  const navigate = useNavigate();

  useEffect(() => {
    // 1. Extract token & error from URL
    const token = searchParams.get('token');
    const error = searchParams.get('error');

    if (token) {
      // 2. Save token to localStorage (or HttpOnly Cookie/SessionStorage)
      localStorage.setItem('jwt_token', token);
      
      // 3. Redirect user to the protected dashboard
      navigate('/dashboard');
    } else if (error) {
      // Handle login failure
      console.error("Login failed:", error);
      navigate('/login');
    }
  }, [searchParams, navigate]);

  return <div>Authenticating... Please wait.</div>;
};

export default OAuthSuccess;
```

---

## 🔒 4. Making Authenticated API Calls

Once the frontend has captured the `jwt_token` from the URL, **every subsequent request** to protected backend APIs MUST include this token in the `Authorization` header.

### Formatting the Header
The header must be formatted as a Bearer token:
`Authorization: Bearer <your_jwt_token>`

### Example using Axios
```javascript
import axios from 'axios';

// Create a configured Axios instance
const api = axios.create({
  baseURL: 'https://service-provider-latest-2.onrender.com/api'
});

// Add an interceptor to inject the token into every request automatically
api.interceptors.request.use((config) => {
  const token = localStorage.getItem('jwt_token');
  
  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }
  
  return config;
});

// Usage anywhere in the frontend:
const fetchUserProfile = async () => {
    try {
        const response = await api.get('/user/profile');
        return response.data;
    } catch (error) {
        if (error.response?.status === 401) {
            // Token expired or invalid - log user out
            localStorage.removeItem('jwt_token');
            window.location.href = '/login';
        }
    }
}
```

### Example using basic `fetch()`
```javascript
const token = localStorage.getItem('jwt_token');

fetch('https://service-provider-latest-2.onrender.com/api/protected-data', {
    method: 'GET',
    headers: {
        'Authorization': `Bearer ${token}`,
        'Content-Type': 'application/json'
    }
})
.then(response => response.json())
.then(data => console.log(data));
```

---

## ⚠️ 5. Backend Configuration Requirements

For this to work smoothly in local development, the backend team MUST configure:

1. **CORS Configuration**: The backend must allow the frontend Origins (e.g., `http://localhost:3000`, `http://localhost:5173`).
2. **Redirect URI Configuration**: Upon successful login, the backend must redirect exactly to the frontend callback route (e.g., `http://localhost:3000/oauth-success?token=xyz`).

## 🛑 6. Logging Out

To log out, the frontend simply deletes the token from local storage and redirects the user to the login page.

```javascript
const logout = () => {
  localStorage.removeItem('jwt_token');
  window.location.href = '/login';
}
```
