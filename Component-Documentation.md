# Component Documentation

This document provides detailed information about the components used in the PASTA Landing Page.

## Main Page Component (+page.svelte)

### Data Structures

#### Features Array
```typescript
const features = [
  {
    icon: string,      // SVG markup for the feature icon
    title: string,     // Feature name
    description: string // Detailed feature description
  }
];
```
- Used to display the key features section
- Each feature has an icon, title, and description
- Icons are SVG elements that can be styled with CSS
- Features are rendered in a responsive grid layout
- Includes hover effects and animations

#### Pricing Tabs Array
```typescript
const pricingTabs = [
  {
    name: string,      // Tab name (e.g., "Monthly", "Annual")
    plans: [
      {
        name: string,      // Plan name (e.g., "Portfolio", "Essential")
        price: string,     // Price display (e.g., "$25")
        annualPrice: string, // Price for annual billing
        period: string,    // Billing period (e.g., "per seat/month")
        purpose: string,   // Plan description
        features: string[] // List of features included
      }
    ]
  }
];
```
- Manages the pricing section with multiple tabs
- Supports both monthly and annual pricing
- Each plan includes detailed features and pricing
- Used to generate pricing cards dynamically
- Enables easy updates to pricing and features

### State Management

#### Tab Management
```typescript
let activeTab = 0;
```
- Controls which pricing tab is currently active
- Used to switch between monthly and annual pricing
- Triggers UI updates when changed
- Default value is 0 (first tab)

#### Form State
```typescript
let sending = false;    // Indicates if form is being submitted
let success = false;    // Indicates if submission was successful
let error = false;      // Indicates if submission failed
```
- Manages the contact form submission state
- Controls loading indicators and feedback messages
- Used to prevent multiple submissions
- Triggers appropriate UI feedback

#### Turnstile Integration
```typescript
let turnstileToken = '';
```
- Stores the Cloudflare Turnstile verification token
- Required for form submission
- Cleared after successful submission
- Used to prevent spam submissions

### Functions

#### Turnstile Response Handler
```typescript
function handleTurnstileResponse(token: string): void {
  turnstileToken = token;
}
```
- Called when Turnstile verification is successful
- Updates the turnstileToken state
- Enables form submission
- Part of the bot protection system

#### Form Submission Handler
```typescript
async function submitForm(form: HTMLFormElement) {
  const formData = new FormData(form);
  const data = Object.fromEntries(formData.entries());
  
  try {
    const response = await fetch('/.netlify/functions/submit-form', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
      },
      body: JSON.stringify({
        ...data,
        'cf-turnstile-response': turnstileToken
      }),
    });

    const result = await response.json();

    if (!response.ok) {
      throw new Error(result.error || 'Form submission failed');
    }

    return { type: 'success' };
  } catch (err) {
    console.error('Form submission error:', err);
    return { type: 'error', message: err instanceof Error ? err.message : 'Unknown error' };
  }
}
```
- Handles the form submission process
- Collects form data
- Adds Turnstile token to submission
- Makes API call to Netlify function
- Handles success and error cases
- Returns appropriate response type

#### Event Handler
```typescript
async function handleSubmit(e: SubmitEvent) {
  e.preventDefault();
  sending = true;
  const form = e.target as HTMLFormElement;
  const result = await submitForm(form);
  sending = false;
  if (result.type === 'success') {
    success = true;
    turnstileToken = '';
    if (window.turnstile) window.turnstile.reset();
    form.reset();
  } else {
    error = true;
  }
}
```
- Handles form submission event
- Prevents default form submission
- Manages loading state
- Processes submission result
- Resets form on success
- Handles error states
- Resets Turnstile widget

### Template Structure

#### Header Section
```svelte
<header class="relative overflow-hidden bg-white">
  <!-- Hero content -->
  <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
    <!-- Title and description -->
    <div class="relative z-10 py-8 bg-white sm:py-16 md:py-20 lg:max-w-2xl lg:w-full lg:py-28 xl:py-32">
      <!-- Content -->
    </div>
  </div>
  <!-- Decorative background -->
  <div class="lg:absolute lg:inset-y-0 lg:right-0 lg:w-1/2">
    <!-- Background gradient and illustration -->
  </div>
</header>
```
- Responsive hero section
- Split layout design
- Gradient background
- Decorative illustration
- Call-to-action buttons

#### Features Section
```svelte
<div class="py-24 bg-white" id="features">
  <!-- Section header -->
  <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
    <!-- Features grid -->
    <div class="grid grid-cols-1 gap-8 sm:grid-cols-2 lg:grid-cols-4">
      {#each features as feature}
        <!-- Feature card -->
      {/each}
    </div>
  </div>
</div>
```
- Responsive grid layout
- Feature cards with icons
- Hover animations
- Fade transitions

#### Pricing Section
```svelte
<div class="py-24 bg-slate-50" id="pricing">
  <!-- Pricing tabs -->
  <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
    <!-- Pricing cards -->
    <div class="mt-12 grid gap-8 lg:grid-cols-4">
      {#each pricingTabs[activeTab].plans as plan}
        <!-- Pricing card -->
      {/each}
    </div>
  </div>
</div>
```
- Tabbed interface
- Pricing cards
- Feature lists
- Call-to-action buttons

#### Contact Form
```svelte
<form on:submit={handleSubmit} class="space-y-6">
  <!-- Form fields -->
  <Turnstile sitekey={import.meta.env.VITE_TURNSTILE_SITE_KEY} callback={handleTurnstileResponse} />
  <!-- Submit button -->
</form>
```
- Form validation
- Turnstile integration
- Loading states
- Success/Error messages

## Turnstile Component

### Props
```typescript
export let sitekey: string;                    // Cloudflare Turnstile site key
export let theme: 'light' | 'dark' | 'auto' = 'light';  // Widget theme
export let callback: ((token: string) => void) | undefined = undefined;  // Success callback
```

### State
```typescript
let widget: string | undefined;                // Widget instance ID
let turnstileElement: HTMLDivElement;          // DOM element reference
```

### Lifecycle Management
```typescript
onMount(() => {
  // Load Turnstile script if not already loaded
  if (!window.turnstile) {
    const script = document.createElement('script');
    script.src = 'https://challenges.cloudflare.com/turnstile/v0/api.js?render=explicit';
    script.async = true;
    script.defer = true;
    document.head.appendChild(script);

    script.onload = () => {
      renderWidget();
    };
  } else {
    renderWidget();
  }

  // Cleanup on component unmount
  return () => {
    if (widget && window.turnstile) {
      window.turnstile.remove(widget);
    }
  };
});
```

### Widget Rendering
```typescript
function renderWidget(): void {
  if (turnstileElement && window.turnstile) {
    const options: TurnstileOptions = {
      sitekey,
      theme,
      callback: (token: string) => {
        if (callback) callback(token);
      }
    };
    widget = window.turnstile.render(turnstileElement, options);
  }
}
```

## Next Steps
- Read the [Build and Deployment](Build-and-Deployment) guide for deployment instructions
- Review [Development Guidelines](Development-Guidelines) for coding standards
- Check out [Troubleshooting](Troubleshooting) for common issues 