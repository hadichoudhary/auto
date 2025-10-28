# Social Media Automation Dashboard

A complete React.js SaaS dashboard for automating posts across multiple social media platforms (LinkedIn, Instagram, Facebook, and X/Twitter).

## Features

- **Multi-Platform Support**: Connect and manage LinkedIn, Instagram, Facebook, and X accounts
- **Bulk Upload**: Upload Excel/CSV files to schedule multiple posts at once
- **Post Management**: View, filter, and manage all scheduled posts
- **Analytics & Reports**: Track performance with charts and detailed statistics
- **Notifications**: Real-time updates on post status and events
- **User Authentication**: Secure login with email/password and OAuth support
- **Responsive Design**: Fully responsive UI that works on all devices

## Tech Stack

- **Frontend**: React.js 18 + Vite
- **Styling**: Tailwind CSS
- **Routing**: React Router v6
- **State Management**: React Context API
- **Database**: Supabase (PostgreSQL)
- **Authentication**: Supabase Auth
- **HTTP Client**: Axios
- **Charts**: Chart.js + react-chartjs-2
- **Icons**: React Icons
- **Notifications**: React Hot Toast
- **Excel/CSV**: XLSX library
- **Date Handling**: Moment.js

## Project Structure

```
src/
├── components/          # Reusable components
│   └── ProtectedRoute.jsx
├── contexts/           # React context providers
│   └── AuthContext.jsx
├── layouts/            # Layout components
│   └── DashboardLayout.jsx
├── pages/              # Page components
│   ├── Dashboard.jsx
│   ├── Login.jsx
│   ├── Signup.jsx
│   ├── Platforms.jsx
│   ├── Upload.jsx
│   ├── Posts.jsx
│   ├── Reports.jsx
│   ├── Notifications.jsx
│   └── Settings.jsx
├── services/           # API and service utilities
│   ├── axios.js
│   └── supabase.js
├── utils/              # Helper functions and constants
│   ├── constants.js
│   └── helpers.js
├── App.tsx             # Main app component
└── main.tsx            # Entry point
```

## Getting Started

### Prerequisites

- Node.js 16+ installed
- A Supabase account and project

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd <project-directory>
```

2. Install dependencies:
```bash
npm install
```

3. Set up environment variables:
The `.env` file is already configured with Supabase credentials.

### Database Setup

1. Go to your Supabase project's SQL Editor
2. Copy the contents of `supabase_schema.sql`
3. Paste and run the SQL script to create all tables and policies

This will create:
- `profiles` table for user profiles
- `platforms` table for social media connections
- `posts` table for scheduled posts
- `notifications` table for user notifications
- All necessary indexes and Row Level Security policies

### Running the Application

Development mode:
```bash
npm run dev
```

Build for production:
```bash
npm run build
```

Preview production build:
```bash
npm run preview
```

## Pages Overview

### Authentication
- **Login** (`/login`): Email/password login with LinkedIn OAuth option
- **Signup** (`/signup`): Create new account with email verification

### Dashboard Pages
- **Dashboard** (`/dashboard`): Overview with KPIs, connected platforms, and quick actions
- **Manage Platforms** (`/platforms`): Connect/disconnect social media accounts
- **Upload Posts** (`/upload`): Bulk upload posts via Excel/CSV with preview
- **Posts** (`/posts`): View and manage all posts with filtering and pagination
- **Reports** (`/reports`): Analytics dashboard with charts and error logs
- **Notifications** (`/notifications`): View post events and system notifications
- **Settings** (`/settings`): Manage profile, connected platforms, and preferences

## Excel Upload Format

When uploading posts via Excel/CSV, use these columns:

| Column Name | Required | Description |
|------------|----------|-------------|
| Post Content (or Content) | Yes | The post text/caption |
| Scheduled Date & Time | Yes | When to post (ISO format) |
| Platform | Yes | LinkedIn, Instagram, Facebook, or X |
| Media URL | No | URL to image/video |
| Status | No | draft or approved (defaults to draft) |

Example:
```
Post Content,Scheduled Date & Time,Platform,Media URL,Status
"Check out our new feature!",2024-01-15 10:00:00,LinkedIn,,approved
"Weekend vibes",2024-01-20 18:00:00,Instagram,https://example.com/image.jpg,draft
```

## Key Features Explained

### Authentication Flow
- Sign up creates a user account and profile automatically
- Login provides JWT token stored in localStorage
- Protected routes redirect to login if not authenticated
- OAuth integration ready for LinkedIn and other platforms

### Platform Management
- Connect platforms via OAuth or manual configuration
- Store platform credentials securely (encrypted tokens)
- Track connection status and token expiration
- Support for custom integrations with client ID/secret

### Post Scheduling
- Upload single or multiple posts via UI or Excel
- Preview data before submission
- Automatic validation of required fields
- Link posts to specific platforms and user accounts

### Security
- Row Level Security (RLS) ensures users only see their data
- All database queries filtered by user ID
- JWT authentication on all API calls
- Secure token storage and management

## Environment Variables

```env
VITE_SUPABASE_URL=<your-supabase-url>
VITE_SUPABASE_ANON_KEY=<your-supabase-anon-key>
VITE_API_BASE_URL=<your-backend-api-url>
```

## API Endpoints (Backend Requirements)

The frontend expects these backend endpoints:

- `POST /api/auth/signup` - Create new account
- `POST /api/auth/login` - Login user
- `GET /api/linkedin/connect` - LinkedIn OAuth
- `GET /api/instagram/connect` - Instagram OAuth
- `GET /api/facebook/connect` - Facebook OAuth
- `GET /api/x/connect` - X/Twitter OAuth
- `POST /api/excel/upload` - Process Excel upload
- `GET /api/posts` - Fetch user posts
- `GET /api/reports` - Fetch analytics data
- `GET /api/notifications` - Fetch notifications
- `PUT /api/user/update` - Update user profile
- `PUT /api/user/summary` - Update email preferences
- `POST /api/platforms/add` - Add custom platform

## Design System

- **Colors**:
  - Primary: Blue (#2563eb)
  - Success: Green (#10b981)
  - Error: Red (#ef4444)
  - Warning: Yellow (#f59e0b)

- **Typography**: System font stack with proper hierarchy
- **Spacing**: Consistent 8px grid system
- **Components**: Rounded corners, subtle shadows, hover states
- **Responsive**: Mobile-first with breakpoints at sm, md, lg, xl

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## License

MIT

## Support

For issues and questions, please open an issue on the GitHub repository.
