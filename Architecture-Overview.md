# Architecture Overview

This document provides a comprehensive overview of the PASTA Landing Page architecture.

## Technical Stack

### Core Technologies
1. **SvelteKit**
   - Modern web framework built on Svelte
   - Provides server-side rendering (SSR) and static site generation (SSG)
   - Handles routing and page transitions

2. **TypeScript**
   - Adds static typing to JavaScript
   - Improves code reliability and maintainability
   - Provides better IDE support and developer experience

3. **Tailwind CSS**
   - Utility-first CSS framework
   - Enables rapid UI development
   - Provides responsive design utilities

4. **Vite**
   - Modern build tool
   - Provides fast development server
   - Optimizes production builds

### Backend Services
1. **Supabase**
   - Backend-as-a-Service (BaaS)
   - Handles form submissions
   - Provides database and authentication services

2. **Cloudflare Turnstile**
   - Bot protection service
   - Prevents spam submissions
   - Zero CAPTCHA experience

3. **Netlify**
   - Hosting and deployment platform
   - Handles serverless functions
   - Provides CDN and SSL

## Project Structure

### Directory Layout
```
├── src/                    # Source code
│   ├── routes/            # SvelteKit routes
│   ├── lib/               # Shared code
│   │   ├── components/    # Reusable components
│   │   ├── types/        # TypeScript types
│   │   └── images/       # Image assets
│   ├── app.css           # Global styles
│   ├── app.d.ts          # TypeScript declarations
│   └── app.html          # HTML template
├── static/               # Static assets
├── build/               # Build output
└── various config files # Configuration files
```

### Key Files

1. **src/routes/+page.svelte**
   - Main landing page component
   - Contains all page sections
   - Handles form submission

2. **src/lib/components/Turnstile.svelte**
   - Cloudflare Turnstile integration
   - Handles bot protection
   - Manages widget lifecycle

3. **src/lib/supabase.ts**
   - Supabase client configuration
   - Handles backend communication

4. **netlify.toml**
   - Netlify deployment configuration
   - Defines build settings
   - Configures redirects

## Data Flow

### Form Submission Flow
1. User fills out contact form
2. Cloudflare Turnstile verifies user
3. Form data is collected
4. Data is sent to Netlify function
5. Netlify function processes data
6. Data is stored in Supabase
7. User receives confirmation

### Component Communication
- Components communicate through props and events
- State is managed locally within components
- Global state is handled through environment variables
- Backend communication is centralized in Supabase client

## Security Architecture

### Frontend Security
- Environment variables for sensitive data
- Cloudflare Turnstile for bot protection
- Input validation and sanitization
- CSRF protection

### Backend Security
- Supabase Row Level Security (RLS)
- API key restrictions
- Data encryption
- Rate limiting

## Performance Considerations

### Optimization Techniques
1. **Code Splitting**
   - Route-based splitting
   - Component lazy loading
   - Dynamic imports

2. **Asset Optimization**
   - Image optimization
   - CSS/JS minification
   - Tree shaking

3. **Caching Strategy**
   - Browser caching
   - CDN caching
   - Service workers

## Next Steps
- Read the [Component Documentation](Component-Documentation) for detailed component information
- Check out [Build and Deployment](Build-and-Deployment) for deployment instructions
- Review [Development Guidelines](Development-Guidelines) for coding standards 