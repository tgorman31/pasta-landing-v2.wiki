# Getting Started

This guide will help you set up and run the PASTA Landing Page project locally.

## Prerequisites
- Node.js (v16 or higher)
- npm (v7 or higher)
- Git

## Environment Setup

### 1. Clone the Repository
```bash
git clone https://github.com/tgorman31/pasta-landing-v2.git
cd pasta-landing-v2
```

### 2. Install Dependencies
```bash
npm install
```

### 3. Environment Configuration
1. Create environment file:
   ```bash
   cp .env.example .env
   ```

2. Configure environment variables in `.env`:
   ```
   SUPABASE_URL="your_supabase_url_here"
   SUPABASE_ANON_KEY="your_supabase_anon_key_here"
   TURNSTILE_SECRET_KEY="your_turnstile_secret_key_here"
   ```

### 4. Start Development Server
```bash
npm run dev
```

The site will be available at `http://localhost:5173`

## Required Services

### Supabase Setup
1. Create a new project at [Supabase](https://supabase.com)
2. Get your project URL and anon key from the project settings
3. Add them to your `.env` file

### Cloudflare Turnstile Setup
1. Sign up for [Cloudflare Turnstile](https://www.cloudflare.com/products/turnstile/)
2. Create a new site
3. Get your site key and secret key
4. Add them to your `.env` file

## Next Steps
- Read the [Architecture Overview](Architecture-Overview) to understand the project structure
- Check out the [Component Documentation](Component-Documentation) for detailed component information
- Review [Development Guidelines](Development-Guidelines) for coding standards 