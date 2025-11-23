# Next.js Starter Template with Supabase

A modern, production-ready Next.js starter template with Supabase authentication, built with TypeScript, Tailwind CSS, and shadcn/ui components.

## Features

- 🚀 **Next.js 14** with App Router
- 🔐 **Supabase Authentication** with email/password
- 🎨 **Modern UI** with Tailwind CSS and shadcn/ui
- 📝 **Form Validation** with React Hook Form and Zod
- 🔒 **Protected Routes** with middleware
- 📱 **Responsive Design** with mobile-first approach
- 🌙 **Dark Mode** support
- ⚡ **TypeScript** for type safety

## Pages

1. **Welcome Page** (`/`) - Landing page with feature overview
2. **Sign Up** (`/signup`) - User registration with password validation
3. **Sign In** (`/login`) - User authentication
4. **Home** (`/home`) - Protected dashboard for authenticated users

## Getting Started

### Prerequisites

- Node.js 18+ 
- npm or yarn
- A Supabase account and project

### Installation

1. Clone this repository:
```bash
git clone <your-repo-url>
cd template
```

2. Install dependencies:
```bash
npm install
```

3. Set up environment variables:
```bash
cp .env.local.example .env.local
```

4. Update `.env.local` with your Supabase credentials:
```env
NEXT_PUBLIC_SUPABASE_URL=your_supabase_project_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
SUPABASE_SERVICE_ROLE_KEY=your_supabase_service_role_key
NEXT_PUBLIC_APP_URL=http://localhost:3000
```

### Supabase Setup

1. Create a new project in [Supabase](https://supabase.com)
2. Go to Settings > API to get your project URL and anon key
3. Enable email authentication in Authentication > Settings
4. Optionally configure email templates in Authentication > Email Templates

### Running the Application

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## Project Structure

```
src/
├── app/                    # Next.js App Router pages
│   ├── globals.css        # Global styles with shadcn theme
│   ├── layout.tsx         # Root layout with AuthProvider
│   ├── page.tsx           # Welcome/landing page
│   ├── login/             # Login page
│   ├── signup/            # Signup page
│   └── home/              # Protected home page
├── components/
│   └── ui/                # shadcn/ui components
│       ├── button.tsx
│       ├── card.tsx
│       ├── input.tsx
│       └── label.tsx
├── contexts/
│   └── AuthContext.tsx    # Authentication context
├── lib/
│   ├── supabase/          # Supabase client configuration
│   │   ├── client.ts      # Browser client
│   │   ├── server.ts      # Server client
│   │   └── middleware.ts  # Auth middleware
│   ├── utils.ts           # Utility functions
│   └── validations/       # Form validation schemas
│       └── auth.ts
└── middleware.ts          # Next.js middleware for auth
```

## Authentication Flow

1. **Welcome Page**: Shows landing page with sign up/sign in options
2. **Sign Up**: Creates new user account with email verification
3. **Sign In**: Authenticates existing users
4. **Home**: Protected dashboard accessible only to authenticated users
5. **Middleware**: Automatically redirects unauthenticated users to login

## Form Validation

The application uses Zod schemas for form validation with the following rules:

### Sign Up
- Email: Valid email format required
- Password: Minimum 8 characters with:
  - At least one uppercase letter
  - At least one lowercase letter
  - At least one number
  - At least one special character
- Confirm Password: Must match the password

### Sign In
- Email: Valid email format required
- Password: Required field

## Styling

The template uses a modern design system with:

- **Tailwind CSS** for utility-first styling
- **shadcn/ui** component library for consistent UI
- **CSS Variables** for theming (light/dark mode)
- **Responsive Design** with mobile-first approach

## Deployment

### Vercel (Recommended)

1. Push your code to GitHub
2. Connect your repository to Vercel
3. Add environment variables in Vercel dashboard
4. Deploy!

### Other Platforms

The application can be deployed to any platform that supports Next.js:
- Netlify
- Railway
- DigitalOcean App Platform
- AWS Amplify

## Customization

### Adding New Pages

1. Create a new folder in `src/app/`
2. Add a `page.tsx` file
3. Use the `useAuth` hook for authentication state
4. Add route protection with middleware if needed

### Styling

- Modify `src/app/globals.css` for global styles
- Update `tailwind.config.ts` for theme customization
- Create new components in `src/components/`

### Authentication

- Extend user profiles in Supabase
- Add social authentication providers
- Implement role-based access control

## Technologies Used

- **Framework**: Next.js 14
- **Language**: TypeScript
- **Styling**: Tailwind CSS
- **UI Components**: shadcn/ui
- **Backend**: Supabase
- **Forms**: React Hook Form
- **Validation**: Zod
- **Icons**: Lucide React

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## License

MIT License - see LICENSE file for details

## Support

For questions and support, please open an issue in the repository.