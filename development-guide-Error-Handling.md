# 🐛 Panduan Error Handling & Debugging - Bengkel Koding Web V2

## 📋 Daftar Isi

1. [Error Handling Strategy](#1-error-handling-strategy)
2. [Common Errors & Solutions](#2-common-errors--solutions)
3. [Debugging Tools](#3-debugging-tools)
4. [Debugging Next.js](#4-debugging-nextjs)
5. [Debugging React Components](#5-debugging-react-components)
6. [Debugging API Calls](#6-debugging-api-calls)
7. [Performance Debugging](#7-performance-debugging)
8. [Production Debugging](#8-production-debugging)

---

## 1. Error Handling Strategy

### 1.1 Error Categories

Project ini menangani 4 kategori error utama:

| Kategori           | Deskripsi                       | Contoh                              |
| ------------------ | ------------------------------- | ----------------------------------- |
| **Client Errors**  | Error di browser/frontend       | Component crashes, state issues     |
| **API Errors**     | Error komunikasi dengan backend | Network errors, 400/500 responses   |
| **Build Errors**   | Error saat build/compile        | TypeScript errors, missing modules  |
| **Runtime Errors** | Error saat aplikasi running     | Null reference, undefined variables |

### 1.2 Error Handling Architecture

```mermaid
graph TD
    A[Error Occurs] --> B{Error Type}

    B -->|Component Error| C[Error Boundary]
    B -->|API Error| D[API Error Handler]
    B -->|Build Error| E[TypeScript/ESLint]
    B -->|Runtime Error| F[Try-Catch]

    C --> G[Fallback UI]
    D --> H[Toast Notification]
    E --> I[Console/Terminal]
    F --> J[Log & Recovery]

    G --> K[User Feedback]
    H --> K
    I --> L[Developer Fix]
    J --> K
```

---

## 2. Common Errors & Solutions

### 2.1 Build & Compilation Errors

#### ❌ Error: TypeScript Type Errors

**Error Message**:

```
Type error: Property 'xyz' does not exist on type 'ABC'
```

**Penyebab**:

- Type definition tidak sesuai
- Missing interface/type
- Typo dalam property name

**Solusi**:

```typescript
// ❌ Bad
const user: User = {
  nama: "John", // Typo: seharusnya 'name'
  email: "john@example.com",
};

// ✅ Good
const user: User = {
  name: "John",
  email: "john@example.com",
};

// Atau explicitly type
interface User {
  name: string;
  email: string;
}
```

**Debug Steps**:

1. Check interface definition di `app/interface/`
2. Verify property names match exactly
3. Use VS Code IntelliSense (Ctrl+Space)
4. Restart TypeScript server (Ctrl+Shift+P → "Restart TS Server")

---

#### ❌ Error: Module Not Found

**Error Message**:

```
Module not found: Can't resolve '@/app/component/Button'
```

**Penyebab**:

- File tidak exist
- Path import salah
- Case sensitivity issue (Windows vs Linux)

**Solusi**:

```typescript
// ❌ Bad - wrong path
import { Button } from "@/app/component/button"; // lowercase

// ✅ Good - correct path
import { Button } from "@/app/component/general/Button";

// ❌ Bad - relative path from root
import { Button } from "../../component/Button";

// ✅ Good - use alias
import { Button } from "@/app/component/general/Button";
```

**Debug Steps**:

1. Verify file exists: `ls app/component/general/Button.tsx`
2. Check exact casing (Button.tsx vs button.tsx)
3. Check `tsconfig.json` paths configuration
4. Clear cache: `rm -rf .next && bun dev`

---

#### ❌ Error: ESLint Warnings

**Error Message**:

```
Warning: React Hook useEffect has a missing dependency
```

**Solusi**:

```typescript
// ❌ Bad - missing dependency
useEffect(() => {
  fetchData(userId);
}, []); // userId should be in dependency array

// ✅ Good
useEffect(() => {
  fetchData(userId);
}, [userId]);

// ✅ Good - if you want to run once
useEffect(() => {
  fetchData(userId);
  // eslint-disable-next-line react-hooks/exhaustive-deps
}, []); // Explicitly disable warning with comment
```

---

### 2.2 Runtime Errors

#### ❌ Error: Cannot Read Property of Undefined

**Error Message**:

```
TypeError: Cannot read property 'name' of undefined
```

**Penyebab**: Accessing property sebelum data loaded

**Solusi**:

```typescript
// ❌ Bad - no null check
const UserProfile = ({ user }) => {
  return <div>{user.name}</div>; // Crash if user is null
};

// ✅ Good - with null check
const UserProfile = ({ user }) => {
  if (!user) return <div>Loading...</div>;
  return <div>{user.name}</div>;
};

// ✅ Better - optional chaining
const UserProfile = ({ user }) => {
  return <div>{user?.name ?? "No name"}</div>;
};

// ✅ Best - with TypeScript
interface Props {
  user: User | null;
}

const UserProfile: React.FC<Props> = ({ user }) => {
  if (!user) return <div>Loading...</div>;
  return <div>{user.name}</div>;
};
```

---

#### ❌ Error: Hydration Mismatch

**Error Message**:

```
Warning: Text content did not match. Server: "..." Client: "..."
```

**Penyebab**: Content berbeda antara server dan client render

**Solusi**:

```typescript
// ❌ Bad - using Date.now() directly
const Component = () => {
  return <div>{Date.now()}</div>; // Different on server vs client
};

// ✅ Good - use useEffect
const Component = () => {
  const [time, setTime] = useState<number | null>(null);

  useEffect(() => {
    setTime(Date.now());
  }, []);

  if (!time) return <div>Loading...</div>;
  return <div>{time}</div>;
};

// ✅ Better - suppress hydration warning if intentional
<div suppressHydrationWarning>{Date.now()}</div>;
```

---

#### ❌ Error: Maximum Update Depth Exceeded

**Error Message**:

```
Error: Maximum update depth exceeded. This can happen when a component calls setState inside useEffect
```

**Penyebab**: Infinite loop di useEffect atau event handler

**Solusi**:

```typescript
// ❌ Bad - infinite loop
const Component = () => {
  const [count, setCount] = useState(0);

  useEffect(() => {
    setCount(count + 1); // Triggers re-render → useEffect → infinite loop
  });

  return <div>{count}</div>;
};

// ✅ Good - with dependency
const Component = () => {
  const [count, setCount] = useState(0);

  useEffect(() => {
    const timer = setTimeout(() => {
      setCount((c) => c + 1);
    }, 1000);

    return () => clearTimeout(timer);
  }, []); // Empty array = run once

  return <div>{count}</div>;
};

// ❌ Bad - setState in render
const Component = () => {
  const [count, setCount] = useState(0);
  setCount(count + 1); // Never do this!
  return <div>{count}</div>;
};

// ✅ Good - setState in event handler
const Component = () => {
  const [count, setCount] = useState(0);

  const handleClick = () => {
    setCount(count + 1);
  };

  return <button onClick={handleClick}>{count}</button>;
};
```

---

### 2.3 API & Network Errors

#### ❌ Error: Network Request Failed

**Error Message**:

```
Error: Network request failed
AxiosError: Request failed with status code 500
```

**Debug Steps**:

1. **Check API URL**:

```typescript
console.log("API URL:", process.env.NEXT_PUBLIC_API_URL_BENGKEL_KODING);
// Should print: http://localhost:8080
```

2. **Check Backend Running**:

```bash
# Test API health
curl http://localhost:8080/api/v1/health
```

3. **Check CORS**:

```typescript
// In API call
try {
  const response = await axios.get(url);
  console.log("Response:", response);
} catch (error) {
  console.error("Error details:", {
    message: error.message,
    response: error.response?.data,
    status: error.response?.status,
  });
}
```

**Solusi untuk CORS**:
Backend harus allow origin:

```javascript
// Backend configuration (example)
app.use(
  cors({
    origin: ["http://localhost:3000", "https://bengkelkoding.dinus.ac.id"],
    credentials: true,
  })
);
```

---

#### ❌ Error: 401 Unauthorized

**Error Message**:

```
Request failed with status code 401
```

**Penyebab**: Token expired atau tidak valid

**Solusi**:

```typescript
// app/api/request.ts - Error handling
export const createRequest = async (url: string): Promise<AxiosResponse> => {
  const accessToken = Cookies.get("access_token");

  if (!accessToken) {
    // Redirect to login
    window.location.href = "/masuk";
    throw new Error("No access token");
  }

  try {
    const config = {
      headers: { Authorization: `Bearer ${accessToken}` },
    };
    const response = await Axios.get(`${API_URL}${url}`, config);
    return response.data;
  } catch (error) {
    if (error.response?.status === 401) {
      // Token expired
      Cookies.remove("access_token");
      Cookies.remove("user_role");
      window.location.href = "/masuk";
    }
    throw error;
  }
};
```

---

#### ❌ Error: 500 Internal Server Error

**Debug Steps**:

```typescript
// Add detailed error logging
try {
  const response = await apiCall();
  return response;
} catch (error) {
  console.error("API Error:", {
    url: error.config?.url,
    method: error.config?.method,
    status: error.response?.status,
    statusText: error.response?.statusText,
    data: error.response?.data,
    headers: error.config?.headers,
  });

  // Show user-friendly message
  toast.error("Terjadi kesalahan server. Silakan coba lagi.");
  throw error;
}
```

---

## 3. Debugging Tools

### 3.1 Browser Developer Tools

#### Chrome DevTools

**Membuka DevTools**:

- Windows/Linux: `F12` atau `Ctrl+Shift+I`
- macOS: `Cmd+Option+I`

**Tab Penting**:

1. **Console** - Lihat logs dan errors

```javascript
// Tambahkan logs untuk debugging
console.log("User data:", user);
console.error("Error occurred:", error);
console.table(arrayOfObjects);
console.group("API Call");
console.log("Request:", request);
console.log("Response:", response);
console.groupEnd();
```

2. **Network** - Monitor API calls

   - Filter by XHR untuk API requests
   - Check status codes (200, 400, 500)
   - Inspect request/response headers
   - View request payload dan response body

3. **Sources** - Set breakpoints

   - Open file dari tree
   - Click line number untuk set breakpoint
   - Refresh page untuk trigger breakpoint
   - Step through code (F10, F11)

4. **React Developer Tools** - Inspect components
   - Install extension: [Chrome](https://chrome.google.com/webstore/detail/react-developer-tools/fmkadmapgofadopljbjfkapdkoienihi)
   - View component tree
   - Inspect props dan state
   - Profile performance

### 3.2 VS Code Debugging

**Setup Debug Configuration**:

Create `.vscode/launch.json`:

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Next.js: debug server-side",
      "type": "node-terminal",
      "request": "launch",
      "command": "bun dev"
    },
    {
      "name": "Next.js: debug client-side",
      "type": "chrome",
      "request": "launch",
      "url": "http://localhost:3000",
      "webRoot": "${workspaceFolder}"
    },
    {
      "name": "Next.js: debug full stack",
      "type": "node-terminal",
      "request": "launch",
      "command": "bun dev",
      "serverReadyAction": {
        "pattern": "started server on .+, url: (https?://.+)",
        "uriFormat": "%s",
        "action": "debugWithChrome"
      }
    }
  ]
}
```

**Menggunakan Debugger**:

1. Set breakpoint (klik kiri line number)
2. Press `F5` atau click "Run and Debug"
3. Select configuration
4. Debug controls: F5 (continue), F10 (step over), F11 (step into)

---

## 4. Debugging Next.js

### 4.1 Debug Server Components

**Log di Server Components**:

```typescript
// app/page.tsx (Server Component)
export default async function HomePage() {
  console.log("This runs on SERVER"); // Muncul di terminal

  const data = await fetchData();
  console.log("Fetched data:", data); // Terminal

  return <div>...</div>;
}
```

**Check Terminal Output**:

```bash
# Terminal tempat bun dev running
This runs on SERVER
Fetched data: { ... }
```

### 4.2 Debug Client Components

**Log di Client Components**:

```typescript
"use client";

export function ClientComponent() {
  console.log("This runs on CLIENT"); // Muncul di browser console

  const [data, setData] = useState(null);

  useEffect(() => {
    console.log("Effect running"); // Browser console
    fetchData().then((result) => {
      console.log("Data loaded:", result); // Browser console
      setData(result);
    });
  }, []);

  return <div>...</div>;
}
```

### 4.3 Debug Middleware

**Add Logs di Middleware**:

```typescript
// middleware.ts
export function middleware(request: NextRequest) {
  console.log("=== MIDDLEWARE START ===");
  console.log("Path:", request.nextUrl.pathname);
  console.log("Cookies:", request.cookies.getAll());

  const accessToken = request.cookies.get("access_token")?.value;
  console.log("Access Token:", accessToken ? "Present" : "Missing");

  // ... validation logic

  console.log("=== MIDDLEWARE END ===");
  return NextResponse.next();
}
```

### 4.4 Debug Routes

**Check Route Matching**:

```typescript
// Tambahkan log untuk debug routing
export const config = {
  matcher: ["/dashboard/:path*"],
};

// Log akan muncul untuk semua /dashboard/* routes
```

---

## 5. Debugging React Components

### 5.1 Component Lifecycle Debugging

```typescript
"use client";

import { useEffect } from "react";

export function DebugComponent() {
  console.log("1. Component rendering");

  useEffect(() => {
    console.log("2. Component mounted (first render)");

    return () => {
      console.log("4. Component will unmount");
    };
  }, []);

  useEffect(() => {
    console.log("3. Component updated");
  });

  return <div>Check console</div>;
}
```

### 5.2 Props Debugging

```typescript
interface Props {
  user: User;
  onUpdate: (user: User) => void;
}

export function UserCard({ user, onUpdate }: Props) {
  // Log props untuk debug
  console.log("UserCard props:", { user, onUpdate });

  // Check props dengan useEffect
  useEffect(() => {
    console.log("User changed:", user);
  }, [user]);

  return <div>...</div>;
}
```

### 5.3 State Debugging

```typescript
"use client";

import { useState, useEffect } from "react";

export function Counter() {
  const [count, setCount] = useState(0);

  // Debug state changes
  useEffect(() => {
    console.log("Count updated:", count);
  }, [count]);

  const increment = () => {
    console.log("Before increment:", count);
    setCount(count + 1);
    console.log("After setState (still old):", count); // Still old value!

    // Use functional update to see new value
    setCount((prev) => {
      console.log("Functional update - prev:", prev);
      return prev + 1;
    });
  };

  return <button onClick={increment}>{count}</button>;
}
```

---

## 6. Debugging API Calls

### 6.1 Debug Request

```typescript
// app/api/request.ts
export const createRequest = async (url: string): Promise<AxiosResponse> => {
  const accessToken = Cookies.get("access_token");

  console.group("🌐 API Request");
  console.log("URL:", `${API_URL}${url}`);
  console.log("Method:", "GET");
  console.log("Token:", accessToken ? "Present" : "Missing");
  console.log("Time:", new Date().toISOString());

  try {
    const config = {
      headers: { Authorization: `Bearer ${accessToken}` },
    };

    const response = await Axios.get(`${API_URL}${url}`, config);

    console.log("✅ Response Status:", response.status);
    console.log("Response Data:", response.data);
    console.groupEnd();

    return response.data;
  } catch (error) {
    console.error("❌ Error Status:", error.response?.status);
    console.error("Error Data:", error.response?.data);
    console.error("Error Message:", error.message);
    console.groupEnd();
    throw error;
  }
};
```

### 6.2 Debug dengan Network Tab

**Browser DevTools → Network**:

1. **Filter XHR/Fetch** - Lihat hanya API calls
2. **Click request** untuk detail:

   - Headers (request & response)
   - Payload (request body)
   - Preview (formatted response)
   - Response (raw data)
   - Timing (performance)

3. **Check important headers**:
   - `Authorization: Bearer <token>`
   - `Content-Type: application/json`
   - `Access-Control-Allow-Origin` (CORS)

### 6.3 Mock API untuk Development

```typescript
// Development mode only
const USE_MOCK_API = process.env.NODE_ENV === "development" && false;

export const fetchCourses = async () => {
  if (USE_MOCK_API) {
    console.log("Using MOCK data");
    return Promise.resolve({
      data: [
        { id: 1, title: "Mock Course 1" },
        { id: 2, title: "Mock Course 2" },
      ],
    });
  }

  // Real API call
  return await createRequest("/api/v1/courses");
};
```

---

## 7. Performance Debugging

### 7.1 React DevTools Profiler

1. Install React DevTools extension
2. Open DevTools → Profiler tab
3. Click record (⚫)
4. Interact dengan aplikasi
5. Stop recording
6. Analyze flame graph:
   - Yellow = slower components
   - Gray = not re-rendered
   - Time = render duration

### 7.2 Debug Re-renders

```typescript
"use client";

import { useEffect, useRef } from "react";

export function DebugRenders({ name, ...props }) {
  const renderCount = useRef(0);

  useEffect(() => {
    renderCount.current += 1;
    console.log(`${name} rendered ${renderCount.current} times`);
    console.log("Props:", props);
  });

  return <div>Check console for render count</div>;
}
```

### 7.3 Performance Metrics

```typescript
"use client";

import { useEffect } from "react";

export function PerformanceMonitor() {
  useEffect(() => {
    // Measure page load time
    if (typeof window !== "undefined" && window.performance) {
      const perfData = window.performance.timing;
      const pageLoadTime = perfData.loadEventEnd - perfData.navigationStart;

      console.log("Page Load Time:", pageLoadTime + "ms");
      console.log(
        "DOM Ready:",
        perfData.domContentLoadedEventEnd - perfData.navigationStart + "ms"
      );
    }
  }, []);

  return null;
}
```

---

## 8. Production Debugging

### 8.1 Error Logging Service

**Setup (contoh dengan console.error)**:

```typescript
// lib/errorLogger.ts
export const logError = (error: Error, context?: any) => {
  if (process.env.NODE_ENV === "production") {
    // Send to logging service (e.g., Sentry, LogRocket)
    console.error("Production Error:", {
      message: error.message,
      stack: error.stack,
      context,
      userAgent: navigator.userAgent,
      url: window.location.href,
      timestamp: new Date().toISOString(),
    });

    // TODO: Send to external service
    // sendToSentry(error, context);
  } else {
    // Development - just console
    console.error("Error:", error, context);
  }
};
```

**Usage**:

```typescript
try {
  await riskyOperation();
} catch (error) {
  logError(error, { userId, action: "submit_assignment" });
  toast.error("Terjadi kesalahan. Tim kami sudah diberitahu.");
}
```

### 8.2 Source Maps

**Enable Source Maps untuk Production**:

`next.config.mjs`:

```javascript
const nextConfig = {
  // ... other config

  productionBrowserSourceMaps: true, // Enable for debugging
  // Warning: This increases build size
};
```

**Note**: Source maps expose source code. Gunakan hanya jika diperlukan.

### 8.3 Error Boundaries

```typescript
// app/component/ErrorBoundary.tsx
"use client";

import React, { Component, ReactNode } from "react";
import { logError } from "@/app/lib/errorLogger";

interface Props {
  children: ReactNode;
  fallback?: ReactNode;
}

interface State {
  hasError: boolean;
  error?: Error;
}

export class ErrorBoundary extends Component<Props, State> {
  constructor(props: Props) {
    super(props);
    this.state = { hasError: false };
  }

  static getDerivedStateFromError(error: Error): State {
    return { hasError: true, error };
  }

  componentDidCatch(error: Error, errorInfo: React.ErrorInfo) {
    console.error("Error caught by boundary:", error, errorInfo);
    logError(error, { componentStack: errorInfo.componentStack });
  }

  render() {
    if (this.state.hasError) {
      return (
        this.props.fallback || (
          <div className="p-8 text-center">
            <h2 className="text-2xl font-bold text-red-600 mb-4">
              Oops! Terjadi Kesalahan
            </h2>
            <p className="text-gray-600 mb-4">
              Mohon maaf, terjadi kesalahan. Silakan refresh halaman.
            </p>
            <button
              onClick={() => window.location.reload()}
              className="px-4 py-2 bg-blue-600 text-white rounded"
            >
              Refresh Halaman
            </button>
          </div>
        )
      );
    }

    return this.props.children;
  }
}
```

**Usage**:

```typescript
// app/layout.tsx
import { ErrorBoundary } from "./component/ErrorBoundary";

export default function RootLayout({ children }) {
  return (
    <html>
      <body>
        <ErrorBoundary>{children}</ErrorBoundary>
      </body>
    </html>
  );
}
```

---

## 9. Debug Checklist

### Before Debugging

- [ ] Clear browser cache
- [ ] Check .env.local configuration
- [ ] Verify backend API is running
- [ ] Check Git branch (development?)
- [ ] Update dependencies (`bun install`)

### During Debugging

- [ ] Read error message carefully
- [ ] Check browser console
- [ ] Check terminal output (for server errors)
- [ ] Use React DevTools
- [ ] Use Network tab for API issues
- [ ] Add console.logs strategically
- [ ] Set breakpoints

### After Fix

- [ ] Test the fix thoroughly
- [ ] Remove debug console.logs
- [ ] Update documentation if needed
- [ ] Commit with clear message
- [ ] Create PR for review

---

## 10. Helpful Resources

### Documentation

- [Next.js Debugging](https://nextjs.org/docs/pages/building-your-application/configuring/debugging)
- [React DevTools](https://react.dev/learn/react-developer-tools)
- [Chrome DevTools](https://developer.chrome.com/docs/devtools/)

### Tools

- [Error Lens](https://marketplace.visualstudio.com/items?itemName=usernamehw.errorlens) - VS Code extension
- [Console Ninja](https://marketplace.visualstudio.com/items?itemName=WallabyJs.console-ninja) - Enhanced console
- [React DevTools](https://chrome.google.com/webstore/detail/react-developer-tools/fmkadmapgofadopljbjfkapdkoienihi)

---

**Happy Debugging! 🐛➡️✅**

---

[← Back: Installation](development-guide-Installation.md) | [Next: Deployment →](development-guide-Deployment.md)
