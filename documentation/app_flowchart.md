flowchart TD
    A[Start] --> B[Sign In Page]
    A --> C[Sign Up Page]
    B --> D[Auth API Route]
    C --> D
    D --> E[Protected Dashboard]
    E --> F[App Sidebar]
    E --> G[Theme Toggle]
    E --> H[Dashboard Content]
    E --> I[Sign Out]
    I --> B