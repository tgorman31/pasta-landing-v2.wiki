# Build and Deployment

This guide explains how to build and deploy the PASTA Landing Page.

## Build Process

### Development Build
1. **Development Server**
   ```bash
   npm run dev
   ```
   - Starts Vite development server
   - Enables hot module replacement (HMR)
   - Provides source maps
   - Available at `http://localhost:5173`

2. **Type Checking**
   ```bash
   npm run check
   ```
   - Runs TypeScript type checking
   - Validates type definitions
   - Helps catch type errors early

### Production Build
1. **Build Command**
   ```bash
   npm run build
   ```
   - Compiles Svelte components
   - Bundles JavaScript
   - Optimizes assets
   - Generates static files

2. **Build Output**
   - Located in `build/` directory
   - Contains optimized static files
   - Ready for deployment

## Deployment

### Netlify Deployment

1. **Configuration (netlify.toml)**
   ```toml
   [build]
     command = "npm run build"
     publish = "build"

   [[redirects]]
     from = "/*"
     to = "/index.html"
     status = 200
   ```

2. **Environment Variables**
   - Set in Netlify dashboard
   - Required variables:
     ```
     SUPABASE_URL
     SUPABASE_ANON_KEY
     TURNSTILE_SECRET_KEY
     ```
   - Securely stored
   - Available during build

3. **Deployment Process**
   - Automatic deployments on git push
   - Preview deployments for pull requests
   - Branch-specific deployments

### Manual Deployment

1. **Build the Project**
   ```bash
   npm run build
   ```

2. **Test the Build**
   ```bash
   npm run preview
   ```

3. **Deploy to Netlify**
   - Install Netlify CLI:
     ```bash
     npm install -g netlify-cli
     ```
   - Login to Netlify:
     ```bash
     netlify login
     ```
   - Deploy:
     ```bash
     netlify deploy --prod
     ```

## Deployment Checklist

### Pre-deployment
1. Run type checking
   ```bash
   npm run check
   ```

2. Test locally
   ```bash
   npm run dev
   ```

3. Build project
   ```bash
   npm run build
   ```

4. Preview build
   ```bash
   npm run preview
   ```

### Deployment
1. Verify environment variables
2. Check build settings
3. Deploy to staging
4. Test staging deployment
5. Deploy to production

### Post-deployment
1. Verify all features
2. Check form submissions
3. Test responsive design
4. Monitor error logs
5. Check performance metrics

## Troubleshooting Deployment

### Common Issues
1. **Build Failures**
   - Check Node.js version
   - Verify dependencies
   - Check environment variables
   - Review build logs

2. **Environment Variables**
   - Verify all required variables are set
   - Check variable values
   - Ensure proper formatting

3. **Redirect Issues**
   - Check netlify.toml configuration
   - Verify SPA routing
   - Test all routes

### Monitoring
1. **Netlify Dashboard**
   - Build status
   - Deployment history
   - Error logs
   - Performance metrics

2. **Analytics**
   - Page views
   - User behavior
   - Error tracking
   - Performance monitoring

## Next Steps
- Review [Development Guidelines](Development-Guidelines) for coding standards
- Check out [Troubleshooting](Troubleshooting) for common issues
- Read [Component Documentation](Component-Documentation) for component details 