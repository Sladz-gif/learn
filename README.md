# LearnCorp - Build. Market. Manage.

A modern digital agency product targeted at university students, built with Next.js, Supabase, and Paystack.

## 🚀 Features

- **Website Builder**: Interactive feature selector with live pricing (starting at 500 GHS)
- **Template Marketplace**: Free and paid templates for marketing and project management
- **Interactive Learning Games**: Text-based decision-making games with leaderboards
- **Admin Dashboard**: Full no-code management system with Kanban boards
- **Payment Integration**: Paystack integration for Ghana Mobile Money and cards
- **Real-time Updates**: Supabase real-time for leaderboards and order tracking

## 🛠 Tech Stack

- **Frontend**: Next.js 14 (App Router), TypeScript, Tailwind CSS, Framer Motion
- **Backend**: Supabase (Database, Auth, Storage, Real-time)
- **Payments**: Paystack (Cards & Mobile Money)
- **Deployment**: Vercel-ready
- **Styling**: Tailwind CSS with custom design system

## 🎨 Design System

- **Colors**: Primary Red (#E60012), Jet Black (#0B0B0B), Pure White (#FFFFFF)
- **Typography**: Inter font family with variable weights
- **Components**: Custom button styles, cards, inputs with consistent spacing
- **Animations**: Framer Motion for smooth interactions
- **Accessibility**: WCAG AA compliant with keyboard navigation

## 📦 Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd learncorp
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up environment variables**
   ```bash
   cp env.example .env.local
   ```

4. **Configure environment variables**
   ```env
   # Supabase Configuration
   NEXT_PUBLIC_SUPABASE_URL=your_supabase_project_url
   NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
   SUPABASE_SERVICE_ROLE_KEY=your_supabase_service_role_key

   # Admin Authentication
   NEXT_ADMIN_PASSWORD=Killa_ntuah
   NEXT_PUBLIC_ADMIN_PASSWORD=Killa_ntuah

   # Paystack Configuration
   PAYSTACK_SECRET_KEY=your_paystack_secret_key
   PAYSTACK_PUBLIC_KEY=your_paystack_public_key
   NEXT_PUBLIC_PAYSTACK_PUBLIC_KEY=your_paystack_public_key

   # App Configuration
   NEXT_PUBLIC_APP_URL=http://localhost:3000
   NEXT_PUBLIC_APP_NAME=LearnCorp

   # Currency Configuration
   DEFAULT_CURRENCY=GHS
   USD_TO_GHS_RATE=12.5
   ```

5. **Set up Supabase database**
   ```bash
   # Run the migration
   npx supabase db reset
   # Or manually run the SQL from supabase/migrations/001_initial_schema.sql
   ```

6. **Seed the database**
   ```bash
   # Run the seed data
   # Execute the SQL from supabase/seed.sql in your Supabase dashboard
   ```

7. **Start the development server**
   ```bash
   npm run dev
   ```

## 🗄 Database Schema

The application uses the following main tables:

- **admins**: Admin users for dashboard access
- **templates**: Template marketplace items
- **games**: Interactive learning games
- **game_results**: Player scores and leaderboards
- **orders**: Website building orders
- **payments**: Payment transactions
- **articles**: CMS articles
- **banners**: Promotional banners
- **discounts**: Discount rules and codes

## 🔧 Configuration

### Supabase Setup

1. Create a new Supabase project
2. Run the migration SQL from `supabase/migrations/001_initial_schema.sql`
3. Run the seed data from `supabase/seed.sql`
4. Configure Row Level Security (RLS) policies
5. Set up Supabase Storage for template files

### Paystack Setup

1. Create a Paystack account
2. Get your public and secret keys
3. Configure webhook URL: `https://yourdomain.com/api/payments/paystack-webhook`
4. Test with Paystack's test mode

### Admin Access

- Default admin password: `Killa_ntuah` (change in production)
- Access admin dashboard at `/admin`
- For production, consider implementing Supabase Auth for admin users

## 🚀 Deployment

### Vercel Deployment

1. **Connect to Vercel**
   ```bash
   npx vercel
   ```

2. **Configure environment variables in Vercel dashboard**

3. **Set up custom domain (optional)**

### Environment Variables for Production

```env
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_anon_key
SUPABASE_SERVICE_ROLE_KEY=your_service_role_key
NEXT_ADMIN_PASSWORD=your_secure_admin_password
PAYSTACK_SECRET_KEY=your_live_paystack_secret_key
PAYSTACK_PUBLIC_KEY=your_live_paystack_public_key
NEXT_PUBLIC_PAYSTACK_PUBLIC_KEY=your_live_paystack_public_key
NEXT_PUBLIC_APP_URL=https://yourdomain.com
```

## 🧪 Testing

```bash
# Run unit tests
npm test

# Run E2E tests
npm run test:e2e

# Run tests in watch mode
npm run test:watch
```

## 📱 Features Overview

### Website Builder
- Interactive feature selector with live pricing
- Base price: 500 GHS for single-page portfolio
- Feature catalog with pricing and delivery estimates
- Rush order option (+30% for faster delivery)
- Contact form and payment integration

### Template Marketplace
- Free and paid templates
- Category and specialty filtering
- Preview modals with download functionality
- Paystack integration for paid templates
- Admin upload and management system

### Interactive Learning Games
- 10-choice branching story games
- Real-time scoring system
- Global leaderboards
- Marketing and PM decision-making scenarios
- Player name tracking and results storage

### Admin Dashboard
- Password-protected access
- Order management with Kanban boards
- Template upload and management
- Game creation and editing
- Content management system
- Analytics and reporting

## 🔒 Security

- Row Level Security (RLS) enabled on all tables
- Admin password authentication (recommend Supabase Auth for production)
- Paystack webhook signature verification
- Environment variable protection
- CORS and security headers configured

## 🎯 Performance

- Lighthouse score target: >=90 for accessibility and performance
- Optimized images and assets
- Lazy loading for components
- Efficient database queries with proper indexing
- CDN-ready static assets

## 📞 Support

For support and questions:
- Email: support@learncorp.com
- Documentation: `/design-system` page
- GitHub Issues: [Create an issue](https://github.com/your-repo/issues)

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## 🎉 Acknowledgments

- Built for university students in Ghana
- Remote-first team
- Open source community
- Supabase and Vercel for infrastructure
- Paystack for payment processing

---

**LearnCorp** - Helping student founders build, market, and manage better projects. 🇬🇭

# learn
