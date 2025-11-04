# 💻 Next.js TypeScript Coding Standards

## 🎯 Overview

Dokumen ini berisi panduan coding standards dan best practices untuk proyek Bengkel Koding Web V2 yang dibangun dengan Next.js 14, TypeScript, dan Tailwind CSS.

---

## 📁 Project Structure

### Directory Organization

```
bengkelkoding-web-v2/
├── app/                          # Next.js App Router
│   ├── (auth)/                  # Route group: Authentication
│   ├── (landing)/               # Route group: Public pages
│   ├── (dashboard)/             # Route group: Protected pages
│   ├── api/                     # API integration modules
│   ├── component/               # Shared components
│   ├── interface/               # TypeScript interfaces
│   ├── lib/                     # Utility functions
│   ├── globals.css              # Global styles
│   └── layout.tsx               # Root layout
│
├── public/                       # Static assets
│   ├── img/                     # Images
│   ├── logo/                    # Logos
│   └── data/                    # Static data files
│
├── middleware.ts                 # Next.js middleware
├── next.config.mjs              # Next.js configuration
├── tailwind.config.ts           # Tailwind configuration
├── tsconfig.json                # TypeScript configuration
└── package.json                 # Dependencies
```

---

## 📝 File Naming Conventions

### General Rules

| File Type              | Convention                  | Example                           |
| ---------------------- | --------------------------- | --------------------------------- |
| **React Components**   | PascalCase                  | `UserProfile.tsx`                 |
| **Pages (App Router)** | kebab-case                  | `page.tsx`, `not-found.tsx`       |
| **API Modules**        | camelCase                   | `auth.ts`, `courses.ts`           |
| **Interfaces**         | PascalCase                  | `User.ts`, `Course.ts`            |
| **Utilities**          | camelCase                   | `formatDate.ts`, `getRolePath.ts` |
| **Hooks**              | camelCase with `use` prefix | `useAuth.ts`, `useCourse.ts`      |
| **Constants**          | UPPER_SNAKE_CASE            | `API_ENDPOINTS.ts`                |

### Examples

```typescript
// ✅ Good
app / component / general / Button.tsx;
app / api / auth.ts;
app / interface / User.ts;
app / lib / formatDate.ts;

// ❌ Bad
app / component / general / button.tsx;
app / api / Auth.ts;
app / interface / user.ts;
app / lib / format - date.ts;
```

---

## 🎨 Code Style Guide

### TypeScript

#### 1. Type Definitions

```typescript
// ✅ Good - Use interfaces for object shapes
interface User {
  id: number;
  name: string;
  email: string;
  role: "student" | "asisten" | "dosen" | "admin" | "superadmin";
}

// ✅ Good - Use type for unions and complex types
type Status = "active" | "inactive" | "pending";
type ApiResponse<T> = {
  data: T;
  meta: {
    status: number;
    message: string;
  };
};

// ❌ Bad - Mixing interfaces and types unnecessarily
type User = {
  id: number;
  name: string;
};
```

#### 2. Function Signatures

```typescript
// ✅ Good - Explicit return types
export const fetchUser = async (id: number): Promise<User> => {
  const response = await api.get(`/users/${id}`);
  return response.data;
};

// ✅ Good - Type parameters for generics
export const fetchData = async <T>(url: string): Promise<T> => {
  const response = await api.get(url);
  return response.data;
};

// ❌ Bad - No return type
export const fetchUser = async (id: number) => {
  const response = await api.get(`/users/${id}`);
  return response.data;
};
```

#### 3. Component Props

```typescript
// ✅ Good - Interface for component props
interface ButtonProps {
  label: string;
  onClick: () => void;
  variant?: "primary" | "secondary";
  disabled?: boolean;
  children?: React.ReactNode;
}

export const Button: React.FC<ButtonProps> = ({
  label,
  onClick,
  variant = "primary",
  disabled = false,
}) => {
  return (
    <button
      onClick={onClick}
      disabled={disabled}
      className={`btn btn-${variant}`}
    >
      {label}
    </button>
  );
};

// ❌ Bad - No props interface
export const Button = ({ label, onClick, variant, disabled }) => {
  // No type safety
};
```

---

### React Components

#### 1. Component Structure

```typescript
// ✅ Good - Clean component structure
"use client"; // Only if needed

import React, { useState, useEffect } from "react";
import { SomeComponent } from "@/app/component/SomeComponent";
import type { User } from "@/app/interface/User";

interface UserCardProps {
  user: User;
  onEdit?: (user: User) => void;
}

export const UserCard: React.FC<UserCardProps> = ({ user, onEdit }) => {
  // State
  const [isEditing, setIsEditing] = useState(false);

  // Effects
  useEffect(() => {
    // Side effects here
  }, []);

  // Handlers
  const handleEdit = () => {
    setIsEditing(true);
    onEdit?.(user);
  };

  // Render
  return (
    <div className="user-card">
      <h3>{user.name}</h3>
      <p>{user.email}</p>
      {onEdit && <button onClick={handleEdit}>Edit</button>}
    </div>
  );
};
```

#### 2. Server vs Client Components

```typescript
// ✅ Good - Server Component (default)
// app/page.tsx
import { fetchCourses } from "@/app/api/courses";

export default async function CoursesPage() {
  const courses = await fetchCourses();

  return (
    <div>
      <h1>Courses</h1>
      {courses.map((course) => (
        <CourseCard key={course.id} course={course} />
      ))}
    </div>
  );
}

// ✅ Good - Client Component (with 'use client')
// app/component/CourseCard.tsx
("use client");

import { useState } from "react";

export const CourseCard = ({ course }) => {
  const [enrolled, setEnrolled] = useState(false);

  return <div onClick={() => setEnrolled(true)}>{course.title}</div>;
};
```

---

### API Integration

#### 1. API Module Structure

```typescript
// app/api/courses.ts
import { createRequest, createPostRequest } from "./request";
import type { Course, CourseResponse } from "@/app/interface/Course";

const API_URL = process.env.NEXT_PUBLIC_API_URL_BENGKEL_KODING || "";

/**
 * Fetch all courses
 * @returns Promise<CourseResponse>
 */
export const fetchCourses = async (): Promise<CourseResponse> => {
  try {
    const response = await createRequest("/api/v1/courses");
    return response.data;
  } catch (error) {
    console.error("Error fetching courses:", error);
    throw error;
  }
};

/**
 * Create a new course
 * @param courseData - Course data to create
 * @returns Promise<Course>
 */
export const createCourse = async (
  courseData: Partial<Course>
): Promise<Course> => {
  try {
    const response = await createPostRequest("/api/v1/courses", courseData);
    return response.data;
  } catch (error) {
    console.error("Error creating course:", error);
    throw error;
  }
};
```

#### 2. Error Handling

```typescript
// ✅ Good - Comprehensive error handling
export const fetchUserData = async (userId: number): Promise<User> => {
  try {
    const response = await createRequest(`/api/v1/users/${userId}`);
    return response.data;
  } catch (error) {
    if (error.response) {
      // Server responded with error
      throw {
        message: error.response.data.meta.message,
        status: error.response.status,
      };
    } else if (error.request) {
      // No response received
      throw {
        message: "Network error. Please check your connection.",
      };
    } else {
      // Request setup error
      throw {
        message: "An unexpected error occurred.",
      };
    }
  }
};
```

---

### Styling with Tailwind CSS

#### 1. Class Organization

```typescript
// ✅ Good - Organized and readable
<div className="
  flex items-center justify-between
  p-4 rounded-lg
  bg-white hover:bg-gray-50
  border border-gray-200
  transition-colors duration-200
">
  <h3 className="text-lg font-semibold text-gray-900">
    Title
  </h3>
  <button className="
    px-4 py-2
    bg-blue-600 hover:bg-blue-700
    text-white font-medium
    rounded-md
    transition-colors
  ">
    Action
  </button>
</div>

// ❌ Bad - Unorganized
<div className="flex p-4 bg-white border rounded-lg items-center justify-between border-gray-200 hover:bg-gray-50">
```

#### 2. Reusable Styles

```typescript
// ✅ Good - Create style constants for repeated patterns
const buttonStyles = {
  base: "px-4 py-2 rounded-md font-medium transition-colors",
  primary: "bg-blue-600 hover:bg-blue-700 text-white",
  secondary: "bg-gray-200 hover:bg-gray-300 text-gray-900",
};

<button className={`${buttonStyles.base} ${buttonStyles.primary}`}>
  Submit
</button>;
```

---

## 🔐 Authentication & Authorization

### Middleware Pattern

```typescript
// middleware.ts
import { NextResponse } from "next/server";
import type { NextRequest } from "next/server";

export function middleware(request: NextRequest) {
  const accessToken = request.cookies.get("access_token")?.value;
  const role = request.cookies.get("user_role")?.value;

  // Check authentication
  if (!accessToken || !role) {
    return NextResponse.redirect(new URL("/masuk", request.url));
  }

  // Validate token
  try {
    const payload = JSON.parse(
      Buffer.from(accessToken.split(".")[1], "base64").toString()
    );

    // Check expiry
    if (payload.exp < Math.floor(Date.now() / 1000)) {
      throw new Error("Token expired");
    }

    // Check role authorization
    const allowedPaths = getRoleAllowedPaths(role);
    if (!isPathAllowed(request.nextUrl.pathname, allowedPaths)) {
      return NextResponse.redirect(new URL("/unauthorized", request.url));
    }
  } catch (error) {
    return NextResponse.redirect(new URL("/masuk", request.url));
  }

  return NextResponse.next();
}

export const config = {
  matcher: ["/dashboard/:path*"],
};
```

---

## 🧪 Testing Guidelines

### Component Testing

```typescript
// __tests__/components/Button.test.tsx
import { render, screen, fireEvent } from "@testing-library/react";
import { Button } from "@/app/component/general/Button";

describe("Button Component", () => {
  it("renders with correct label", () => {
    render(<Button label="Click me" onClick={() => {}} />);
    expect(screen.getByText("Click me")).toBeInTheDocument();
  });

  it("calls onClick when clicked", () => {
    const handleClick = jest.fn();
    render(<Button label="Click me" onClick={handleClick} />);

    fireEvent.click(screen.getByText("Click me"));
    expect(handleClick).toHaveBeenCalledTimes(1);
  });

  it("is disabled when disabled prop is true", () => {
    render(<Button label="Click me" onClick={() => {}} disabled />);
    expect(screen.getByText("Click me")).toBeDisabled();
  });
});
```

---

## 📦 State Management (Jotai)

### Atom Definition

```typescript
// app/store/userAtom.ts
import { atom } from "jotai";
import type { User } from "@/app/interface/User";

// User atom
export const userAtom = atom<User | null>(null);

// Derived atom
export const isAuthenticatedAtom = atom((get) => get(userAtom) !== null);

// Async atom
export const userDataAtom = atom(async (get) => {
  const user = get(userAtom);
  if (!user) return null;

  const response = await fetch(`/api/users/${user.id}`);
  return response.json();
});
```

### Using Atoms

```typescript
"use client";

import { useAtom } from "jotai";
import { userAtom, isAuthenticatedAtom } from "@/app/store/userAtom";

export const UserProfile = () => {
  const [user, setUser] = useAtom(userAtom);
  const [isAuthenticated] = useAtom(isAuthenticatedAtom);

  if (!isAuthenticated) {
    return <div>Please log in</div>;
  }

  return (
    <div>
      <h2>{user?.name}</h2>
      <p>{user?.email}</p>
    </div>
  );
};
```

---

## 🛠️ Environment Setup

### Development Environment

```bash
# Install dependencies
bun install

# Run development server
bun dev

# Build for production
bun build

# Start production server
bun start

# Lint code
bun lint
```

### Environment Variables

```env
# .env.local
NEXT_PUBLIC_API_URL_BENGKEL_KODING=http://localhost:8080
NEXT_PUBLIC_GETAPICLASSROOM_URL_BENGKEL_KODING=http://localhost:8080
NEXT_PUBLIC_API_LOGIN_WITH_GOOGLE=http://localhost:8080
NEXT_PUBLIC_IMAGE_DOMAINS=domain1.com,domain2.com
NEXT_PUBLIC_RECAPTCHA_SITE_KEY=your_site_key
RECAPTCHA_SECRET_KEY=your_secret_key
```

---

## 🚀 Performance Best Practices

### 1. Image Optimization

```typescript
// ✅ Good - Use next/image
import Image from 'next/image';

<Image
  src="/img/course-thumbnail.jpg"
  alt="Course Thumbnail"
  width={400}
  height={300}
  priority // For above-the-fold images
/>

// ❌ Bad - Regular img tag
<img src="/img/course-thumbnail.jpg" alt="Course" />
```

### 2. Dynamic Imports

```typescript
// ✅ Good - Code splitting with dynamic import
import dynamic from "next/dynamic";

const HeavyComponent = dynamic(() => import("@/app/component/HeavyComponent"), {
  loading: () => <p>Loading...</p>,
});
```

### 3. Memoization

```typescript
import { useMemo, useCallback } from "react";

export const ExpensiveComponent = ({ data }) => {
  // Memoize expensive calculations
  const processedData = useMemo(() => {
    return data.map((item) => expensiveOperation(item));
  }, [data]);

  // Memoize callbacks
  const handleClick = useCallback(() => {
    console.log("Clicked!");
  }, []);

  return <div>{/* ... */}</div>;
};
```

---

## 📚 Documentation

### Code Comments

````typescript
/**
 * Fetches user data from the API
 *
 * @param userId - The ID of the user to fetch
 * @returns Promise resolving to User object
 * @throws Error if user not found or network error
 *
 * @example
 * ```typescript
 * const user = await fetchUser(123);
 * console.log(user.name);
 * ```
 */
export const fetchUser = async (userId: number): Promise<User> => {
  // Implementation
};
````

---

## ✅ Code Review Checklist

- [ ] TypeScript types are properly defined
- [ ] Components have proper prop types
- [ ] Error handling is implemented
- [ ] Loading states are handled
- [ ] Accessibility considerations (ARIA labels, semantic HTML)
- [ ] Responsive design (mobile, tablet, desktop)
- [ ] Performance optimization (memoization, lazy loading)
- [ ] Code is properly formatted (Prettier)
- [ ] No console.log in production code
- [ ] Environment variables used correctly
- [ ] Security considerations (XSS, CSRF)

---

[← Back: Database Schema](development-guide-Database-Schema.md) | [Next: UI/UX Standards →](development-guide-UI-UX-Standards.md)
