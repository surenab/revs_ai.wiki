# Frontend Development Guide

Complete guide to developing the StockApp React TypeScript frontend.

## 📋 Table of Contents

- [Architecture Overview](#architecture-overview)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Development Setup](#development-setup)
- [Component Architecture](#component-architecture)
- [API Integration](#api-integration)
- [State Management](#state-management)
- [Styling & Design](#styling--design)
- [Routing](#routing)
- [Development Workflow](#development-workflow)
- [Common Tasks](#common-tasks)
- [Best Practices](#best-practices)

---

## Architecture Overview

StockApp frontend is built as a modern Single Page Application (SPA) using React 19 with TypeScript. The architecture follows a component-based, modular design pattern with clear separation of concerns.

### Key Principles

- **Component-Based**: Reusable, composable React components
- **Type-Safe**: Full TypeScript coverage for type safety
- **API-First**: RESTful API integration with Axios
- **Context-Based State**: React Context API for global state
- **Responsive Design**: Mobile-first, works on all devices
- **Performance Optimized**: Code splitting, lazy loading, memoization

---

## Tech Stack

### Core Framework
- **React 19.2.0** - UI library
- **TypeScript 5.9** - Type safety
- **Vite 7.2** - Build tool and dev server

### UI & Styling
- **Tailwind CSS 3.4** - Utility-first CSS framework
- **Framer Motion 12.23** - Animation library
- **Heroicons** - Icon library
- **Lucide React** - Additional icons

### Routing & Navigation
- **React Router DOM 7.9** - Client-side routing

### Forms & Validation
- **React Hook Form 7.66** - Form management
- **Zod 4.1** - Schema validation
- **@hookform/resolvers** - Form validation integration

### Data Fetching
- **Axios 1.13** - HTTP client

### Data Visualization
- **Recharts 3.5** - Chart library for stock price visualization

### Utilities
- **React Hot Toast 2.6** - Toast notifications
- **jsPDF 3.0** - PDF generation
- **date-fns 4.1** - Date manipulation

---

## Project Structure



---

## Development Setup

### Prerequisites

- **Node.js 18+** and npm
- Backend API running (see [Backend Development](Backend-Development))

### Installation

```bash
# Navigate to frontend directory
cd frontend

# Install dependencies
npm install

# Start development server
npm run dev
```

The frontend will be available at **http://localhost:3000** (or port shown in terminal).

### Environment Configuration

Create `.env` file in `frontend/` directory:

```env
VITE_API_URL=http://localhost:8080
VITE_API_BASE_PATH=/api/v1
```

### Available Scripts

```bash
# Development server with hot reload
npm run dev

# Production build
npm run build

# Preview production build
npm run preview

# Lint code
npm run lint
```

---

## Component Architecture

### Component Types

#### 1. **Page Components** (`src/pages/`)
Top-level route components that compose multiple smaller components.

```typescript
// Example: Stocks.tsx
import { StockCard } from '@/components/stocks/StockCard';
import { StockFilters } from '@/components/stocks/StockFilters';

export function Stocks() {
  // Page logic and state
  return (
    <Layout>
      <StockFilters />
      <div className="grid">
        {stocks.map(stock => (
          <StockCard key={stock.id} stock={stock} />
        ))}
      </div>
    </Layout>
  );
}
```

#### 2. **Feature Components** (`src/components/stocks/`)
Domain-specific components for stock-related features.

```typescript
// Example: StockCard.tsx
interface StockCardProps {
  stock: Stock;
  onAddToWatchlist?: (stock: Stock) => void;
}

export function StockCard({ stock, onAddToWatchlist }: StockCardProps) {
  // Component implementation
}
```

#### 3. **Layout Components** (`src/components/layout/`)
Structural components for page layout.

#### 4. **Common Components** (`src/components/common/`)
Reusable UI components used across the app.

### Component Patterns

#### Functional Components with Hooks

```typescript
import { useState, useEffect } from 'react';

export function MyComponent() {
  const [data, setData] = useState(null);
  
  useEffect(() => {
    // Fetch data
  }, []);
  
  return <div>{/* JSX */}</div>;
}
```

#### Custom Hooks

```typescript
// hooks/useStockData.ts
export function useStockData(symbol: string) {
  const [stock, setStock] = useState(null);
  const [loading, setLoading] = useState(true);
  
  useEffect(() => {
    // Fetch stock data
  }, [symbol]);
  
  return { stock, loading };
}
```

---

## API Integration

### API Client Setup

The API client is configured in `src/lib/api.ts`:

```typescript
import axios from 'axios';

const api = axios.create({
  baseURL: import.meta.env.VITE_API_URL + '/api/v1',
  headers: {
    'Content-Type': 'application/json',
  },
});

// Request interceptor for auth token
api.interceptors.request.use((config) => {
  const token = localStorage.getItem('token');
  if (token) {
    config.headers.Authorization = `Token ${token}`;
  }
  return config;
});

// Response interceptor for error handling
api.interceptors.response.use(
  (response) => response,
  (error) => {
    // Handle errors globally
    return Promise.reject(error);
  }
);

export default api;
```

### Making API Calls

```typescript
import api from '@/lib/api';

// GET request
const fetchStocks = async () => {
  const response = await api.get('/stocks/stocks/');
  return response.data;
};

// POST request
const createOrder = async (orderData: OrderData) => {
  const response = await api.post('/stocks/orders/', orderData);
  return response.data;
};

// PUT/PATCH request
const updateProfile = async (profileData: ProfileData) => {
  const response = await api.put('/users/me/', profileData);
  return response.data;
};

// DELETE request
const removeFromWatchlist = async (id: string) => {
  await api.delete(`/stocks/watchlist/${id}/`);
};
```

### TypeScript Interfaces

Define types for API responses:

```typescript
// types/stock.ts
export interface Stock {
  id: string;
  symbol: string;
  name: string;
  exchange: string;
  sector: string;
  market_cap: number;
  latest_price?: {
    close_price: number;
    price_change: number;
    price_change_percent: number;
  };
}

export interface StockPrice {
  date: string;
  open_price: number;
  high_price: number;
  low_price: number;
  close_price: number;
  volume: number;
}
```

---

## State Management

### React Context API

The app uses React Context for global state management:

#### Auth Context

```typescript
// contexts/AuthContext.tsx
export function AuthProvider({ children }) {
  const [user, setUser] = useState(null);
  const [loading, setLoading] = useState(true);
  
  // Auth methods: login, logout, register
  
  return (
    <AuthContext.Provider value={{ user, login, logout }}>
      {children}
    </AuthContext.Provider>
  );
}

// Usage in components
const { user, login } = useAuth();
```

#### Watchlist Context

```typescript
// contexts/WatchlistContext.tsx
export function WatchlistProvider({ children }) {
  const [watchlist, setWatchlist] = useState([]);
  
  // Watchlist methods: add, remove, update
  
  return (
    <WatchlistContext.Provider value={{ watchlist, addToWatchlist }}>
      {children}
    </WatchlistContext.Provider>
  );
}
```

### Local State

Use `useState` for component-specific state:

```typescript
const [selectedInterval, setSelectedInterval] = useState('1d');
const [filters, setFilters] = useState({ exchange: '', sector: '' });
```

### Derived State

Use `useMemo` for computed values:

```typescript
const filteredStocks = useMemo(() => {
  return stocks.filter(stock => {
    // Filter logic
  });
}, [stocks, filters]);
```

---

## Styling & Design

### Tailwind CSS

The app uses Tailwind CSS for styling. Configure in `tailwind.config.js`:

```javascript
export default {
  content: [
    "./index.html",
    "./src/**/*.{js,ts,jsx,tsx}",
  ],
  theme: {
    extend: {
      colors: {
        primary: '#your-color',
      },
    },
  },
  plugins: [],
}
```

### Usage Examples

```tsx
// Utility classes
<div className="flex items-center justify-between p-4 bg-white rounded-lg shadow-md">
  <h2 className="text-2xl font-bold text-gray-800">Title</h2>
  <button className="px-4 py-2 bg-blue-500 text-white rounded hover:bg-blue-600">
    Click
  </button>
</div>

// Responsive design
<div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4">
  {/* Content */}
</div>

// Dark mode support
<div className="bg-white dark:bg-gray-800 text-gray-900 dark:text-white">
  {/* Content */}
</div>
```

### Glassmorphism Effects

```tsx
<div className="backdrop-blur-md bg-white/10 border border-white/20 rounded-lg">
  {/* Glassmorphic content */}
</div>
```

### Animations with Framer Motion

```tsx
import { motion } from 'framer-motion';

<motion.div
  initial={{ opacity: 0, y: 20 }}
  animate={{ opacity: 1, y: 0 }}
  transition={{ duration: 0.3 }}
>
  {/* Animated content */}
</motion.div>
```

---

## Routing

### Route Configuration

Routes are defined in `App.tsx`:

```typescript
import { BrowserRouter, Routes, Route } from 'react-router-dom';
import { ProtectedRoute } from '@/components/ProtectedRoute';

function App() {
  return (
    <BrowserRouter>
      <Routes>
        <Route path="/login" element={<Login />} />
        <Route path="/register" element={<Register />} />
        <Route
          path="/dashboard"
          element={
            <ProtectedRoute>
              <Dashboard />
            </ProtectedRoute>
          }
        />
        <Route
          path="/stocks"
          element={
            <ProtectedRoute>
              <Stocks />
            </ProtectedRoute>
          }
        />
        <Route
          path="/stocks/:symbol"
          element={
            <ProtectedRoute>
              <StockDetail />
            </ProtectedRoute>
          }
        />
      </Routes>
    </BrowserRouter>
  );
}
```

### Protected Routes

```typescript
// components/ProtectedRoute.tsx
export function ProtectedRoute({ children }) {
  const { user, loading } = useAuth();
  
  if (loading) return <LoadingSpinner />;
  if (!user) return <Navigate to="/login" />;
  
  return children;
}
```

### Navigation

```typescript
import { useNavigate, useParams } from 'react-router-dom';

function MyComponent() {
  const navigate = useNavigate();
  const { symbol } = useParams();
  
  const handleClick = () => {
    navigate('/stocks/AAPL');
  };
  
  return <button onClick={handleClick}>Go to AAPL</button>;
}
```

---

## Development Workflow

### Adding a New Page

1. **Create page component** in `src/pages/`:
```typescript
// pages/NewPage.tsx
export function NewPage() {
  return (
    <Layout>
      <h1>New Page</h1>
    </Layout>
  );
}
```

2. **Add route** in `App.tsx`:
```typescript
<Route path="/new-page" element={<NewPage />} />
```

3. **Add navigation link** in `Navbar.tsx`:
```typescript
<Link to="/new-page">New Page</Link>
```

### Adding a New Component

1. **Create component** in appropriate directory:
```typescript
// components/stocks/NewComponent.tsx
interface NewComponentProps {
  // Props definition
}

export function NewComponent({ ...props }: NewComponentProps) {
  return <div>{/* Component JSX */}</div>;
}
```

2. **Export from index** (if using barrel exports):
```typescript
// components/stocks/index.ts
export { NewComponent } from './NewComponent';
```

3. **Use in pages/components**:
```typescript
import { NewComponent } from '@/components/stocks/NewComponent';
```

### Adding API Endpoints

1. **Add method** in `src/lib/api.ts`:
```typescript
export const fetchNewData = async () => {
  const response = await api.get('/new-endpoint/');
  return response.data;
};
```

2. **Define TypeScript interface**:
```typescript
export interface NewData {
  id: string;
  // ... other fields
}
```

3. **Use in components**:
```typescript
const [data, setData] = useState<NewData | null>(null);

useEffect(() => {
  fetchNewData().then(setData);
}, []);
```

---

## Common Tasks

### Real-time Data Updates

```typescript
useEffect(() => {
  const interval = setInterval(() => {
    fetchStockData(symbol).then(setStock);
  }, 5000); // Update every 5 seconds
  
  return () => clearInterval(interval);
}, [symbol]);
```

### Form Handling

```typescript
import { useForm } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';
import { z } from 'zod';

const schema = z.object({
  email: z.string().email(),
  password: z.string().min(8),
});

function LoginForm() {
  const { register, handleSubmit, formState: { errors } } = useForm({
    resolver: zodResolver(schema),
  });
  
  const onSubmit = (data) => {
    // Handle form submission
  };
  
  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <input {...register('email')} />
      {errors.email && <span>{errors.email.message}</span>}
      <button type="submit">Submit</button>
    </form>
  );
}
```

### Error Handling

```typescript
try {
  const data = await api.get('/endpoint/');
  setData(data);
} catch (error) {
  if (error.response?.status === 401) {
    // Handle unauthorized
    navigate('/login');
  } else {
    toast.error('An error occurred');
  }
}
```

### Loading States

```typescript
const [loading, setLoading] = useState(true);

useEffect(() => {
  setLoading(true);
  fetchData()
    .then(setData)
    .finally(() => setLoading(false));
}, []);

if (loading) return <LoadingSpinner />;
return <div>{/* Content */}</div>;
```

---

## Best Practices

### Code Organization

- ✅ Keep components small and focused
- ✅ Extract reusable logic into custom hooks
- ✅ Use TypeScript for all components
- ✅ Group related components in folders
- ✅ Use barrel exports for clean imports

### Performance

- ✅ Use `React.memo` for expensive components
- ✅ Use `useMemo` for computed values
- ✅ Use `useCallback` for event handlers passed as props
- ✅ Lazy load routes with `React.lazy`
- ✅ Optimize images and assets

### TypeScript

- ✅ Define interfaces for all props
- ✅ Use strict TypeScript configuration
- ✅ Avoid `any` type
- ✅ Use type guards for runtime checks

### Styling

- ✅ Use Tailwind utility classes
- ✅ Create reusable component classes when needed
- ✅ Maintain consistent spacing and colors
- ✅ Ensure responsive design

### Testing (Future)

- ✅ Write unit tests for utilities
- ✅ Test component rendering
- ✅ Test user interactions
- ✅ Test API integration

---

## Debugging

### React DevTools

Install React DevTools browser extension for component inspection.

### Console Logging

```typescript
console.log('Debug:', { variable1, variable2 });
```

### Network Inspection

Use browser DevTools Network tab to inspect API calls.

### Vite DevTools

Vite provides excellent error messages and hot module replacement.

---

## Build & Deployment

### Production Build

```bash
npm run build
```

This creates optimized production files in `dist/` directory.

### Preview Build

```bash
npm run preview
```

Test production build locally before deployment.

### Environment Variables

Use `VITE_` prefix for environment variables:

```env
VITE_API_URL=https://api.example.com
```

Access in code:
```typescript
const apiUrl = import.meta.env.VITE_API_URL;
```

---

## Resources

- [React Documentation](https://react.dev)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/)
- [Tailwind CSS Docs](https://tailwindcss.com/docs)
- [React Router Docs](https://reactrouter.com)
- [Vite Guide](https://vitejs.dev/guide/)

---

## Getting Help

- Check [Troubleshooting](Troubleshooting) wiki
- Review [API Documentation](API-Documentation)
- Check GitHub issues
- Review component code examples in `src/components/`

---

**Happy Coding! 🚀**