Here's the complete text for the README file:

```markdown
# EcoFinds - Sustainable Marketplace Platform

A modern, full-stack marketplace application focused on promoting sustainable living through the buying and selling of eco-friendly products, community events, and reward systems.

## �� Overview

EcoFinds is a comprehensive marketplace platform that encourages sustainable living by:
- **Marketplace**: Buy and sell pre-owned items to reduce waste
- **Artisan Marketplace**: Support local craftspeople and handmade products
- **Community Events**: Join eco-friendly events and workshops
- **Reward System**: Earn points for sustainable actions and redeem vouchers
- **Leaderboard**: Track your environmental impact and compete with others

## �� Features

### Core Functionality
- **User Authentication**: Email/password and Google OAuth signup
- **Product Listings**: Create, browse, and manage marketplace listings
- **Image Uploads**: Supabase Storage integration for product images
- **Search & Filtering**: Advanced search with category and condition filters
- **Event Management**: Create and RSVP to community events
- **Voucher System**: Earn and redeem points for partner rewards
- **User Profiles**: Track points, achievements, and environmental impact

### Technical Features
- **Real-time Database**: Supabase PostgreSQL with Row Level Security
- **File Storage**: Supabase Storage for images and media
- **Authentication**: Supabase Auth with automatic profile creation
- **Responsive Design**: Mobile-first design with Tailwind CSS
- **Type Safety**: Full TypeScript implementation
- **Modern UI**: shadcn/ui components with beautiful design

## 🛠️ Tech Stack

### Frontend
- **React 18** - Modern React with hooks and functional components
- **TypeScript** - Type-safe development
- **Vite** - Fast build tool and development server
- **Tailwind CSS** - Utility-first CSS framework
- **shadcn/ui** - Beautiful, accessible UI components
- **React Router DOM** - Client-side routing
- **TanStack Query** - Data fetching and caching

### Backend
- **Supabase** - Backend-as-a-Service
  - PostgreSQL Database
  - Authentication & Authorization
  - File Storage
  - Real-time subscriptions
- **Row Level Security (RLS)** - Database-level security policies

## 📁 Project Structure

```
src/
├── components/          # Reusable UI components
│   ├── cards/          # Card components for listings, events, etc.
│   ├── forms/          # Form components
│   └── ui/             # shadcn/ui components
├── contexts/           # React contexts (Auth, etc.)
├── hooks/              # Custom React hooks
├── integrations/       # External service integrations
│   └── supabase/       # Supabase client and types
├── pages/              # Page components
├── services/           # API service layers
├── utils/              # Utility functions and helpers
└── App.tsx             # Main application component
```

## ��️ Database Schema

### Core Tables
- **profiles** - User profiles with points and achievements
- **categories** - Product categories with environmental impact data
- **listings** - Marketplace listings with images and details
- **events** - Community events and workshops
- **event_rsvps** - Event attendance tracking
- **vouchers** - Partner reward vouchers
- **voucher_codes** - User-specific voucher codes
- **points_transactions** - Points earning and spending history

### Key Features
- **Automatic Profile Creation**: Database trigger creates profiles on user signup
- **Environmental Impact Tracking**: CO2 and water savings calculations
- **Image Storage**: Organized storage buckets for different content types
- **Security**: Row Level Security policies for data protection

## 🚀 Getting Started

### Prerequisites
- Node.js 18+ and npm
- Git
- Supabase account (for backend services)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/xaxuti/eco-finds-play.git
   cd eco-finds-play
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up Supabase**
   - Create a new Supabase project
   - Run the migration file: `supabase/migrations/20250906063530_047265b6-c45d-47f7-b54d-351d6e73f8cb.sql`
   - Update the Supabase URL and API key in `src/integrations/supabase/client.ts`

4. **Start the development server**
   ```bash
   npm run dev
   ```

5. **Open your browser**
   Navigate to `http://localhost:5173`

### Database Setup

The application includes a comprehensive database migration that sets up:
- All required tables with proper relationships
- Row Level Security policies
- Database triggers for automatic profile creation
- Default categories and storage buckets
- Sample data seeding functionality

## 🧪 Testing

### Database Connection Test
The application includes built-in database testing utilities:

1. **Browser Test**: Open `test-db.html` in your browser
2. **Node.js Test**: Run `node test-supabase.js` (requires Node.js)
3. **In-App Test**: Use the "Test Database Connection" button on the Auth page

### Sample Data
The application includes a comprehensive sample data seeder that creates:
- 20+ diverse product listings across all categories
- 3 community events with realistic dates
- 4 partner vouchers with varying point costs
- 3 sample user accounts

## 📱 Usage

### For Users
1. **Sign Up**: Create an account with email or Google
2. **Browse Listings**: Explore products by category, condition, or search
3. **Create Listings**: Sell your own items with image uploads
4. **Join Events**: RSVP to community workshops and sales
5. **Earn Points**: Get points for sustainable actions
6. **Redeem Vouchers**: Use points for partner rewards

### For Developers
1. **Database Management**: Use Supabase Dashboard for data management
2. **Image Storage**: Images are automatically uploaded to Supabase Storage
3. **Authentication**: User sessions are managed by Supabase Auth
4. **Real-time Updates**: Data changes are reflected in real-time

## �� Configuration

### Environment Variables
The application uses Supabase configuration in `src/integrations/supabase/client.ts`:
- `SUPABASE_URL`: Your Supabase project URL
- `SUPABASE_PUBLISHABLE_KEY`: Your Supabase anon key

### Customization
- **Categories**: Modify categories in the database migration
- **Point Values**: Adjust point calculations in the services
- **UI Theme**: Customize colors and styling in Tailwind config
- **Storage**: Configure storage buckets in Supabase

## 🚀 Deployment

### Using Lovable
1. Open [Lovable](https://lovable.dev/projects/657ef098-4adf-4d6f-bba3-354eb5e019b7)
2. Click Share → Publish
3. Configure your domain if needed

### Manual Deployment
1. Build the project: `npm run build`
2. Deploy the `dist` folder to your hosting service
3. Ensure environment variables are configured

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/new-feature`
3. Commit your changes: `git commit -m 'Add new feature'`
4. Push to the branch: `git push origin feature/new-feature`
5. Submit a pull request

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🆘 Support

For support and questions:
- Check the [Issues](https://github.com/xaxuti/eco-finds-play/issues) page
- Review the database migration file for schema details
- Test database connection using built-in utilities

## �� Acknowledgments

- Built with [Lovable](https://lovable.dev) for rapid development
- UI components from [shadcn/ui](https://ui.shadcn.com)
- Backend services by [Supabase](https://supabase.com)
- Icons by [Lucide](https://lucide.dev)

---

**Made for the planet** - Promoting sustainable living through technology.
```

This README provides a comprehensive overview of your EcoFinds project, including:

- **Project description** and core features
- **Complete tech stack** breakdown
- **Database schema** documentation
- **Installation and setup** instructions
- **Usage guidelines** for both users and developers
- **Testing information** including the built-in database tests
- **Deployment options** and configuration details
- **Contributing guidelines** and support information

The README is professional, well-structured, and provides all the information needed for someone to understand, set up, and contribute to your project.
