# Routing Reference (React Router v6+)

## Router setup with protected routes

```tsx
// app/router.tsx
import { createBrowserRouter, RouterProvider, Outlet, Navigate } from "react-router-dom";

function ProtectedRoute() {
  const { isAuthenticated } = useAuthStore();
  return isAuthenticated ? <Outlet /> : <Navigate to="/login" replace />;
}

const router = createBrowserRouter([
  { path: "/login", element: <LoginPage /> },
  {
    element: <ProtectedRoute />,
    children: [
      {
        element: <AppLayout />,
        children: [
          { index: true, element: <Navigate to="/dashboard" replace /> },
          { path: "dashboard", element: <DashboardPage /> },
          { path: "users/:id", element: <UserPage /> },
        ],
      },
    ],
  },
  { path: "*", element: <NotFoundPage /> },
]);

export function AppRouter() {
  return <RouterProvider router={router} />;
}
```

## Reading route params

```tsx
function UserPage() {
  const { id } = useParams<{ id: string }>();
  const [searchParams, setSearchParams] = useSearchParams();
  const tab = searchParams.get("tab") ?? "overview";
  ...
}
```

## Programmatic navigation

```tsx
function LogoutButton() {
  const navigate = useNavigate();
  const logout = useAuthStore((s) => s.logout);

  const handleLogout = () => {
    logout();
    navigate("/login", { replace: true });
  };

  return <button onClick={handleLogout}>Logout</button>;
}
```

## Route-level code splitting

```tsx
const DashboardPage = React.lazy(() => import("../features/dashboard/DashboardPage"));
// Use Suspense at router level or at layout level, not per-route.
```
