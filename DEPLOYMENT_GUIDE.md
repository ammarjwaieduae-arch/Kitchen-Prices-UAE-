# Kitchen Pricing App - Deployment Guide

## Quick Start for Vercel

### Prerequisites
- GitHub account
- Vercel account (free tier available)
- Node.js 18+ (for local development)

### Step 1: Push to GitHub

1. Create a new repository on GitHub
2. Clone this project locally:
   ```bash
   git clone <your-repo-url>
   cd kitchen-pricing-app
   ```

3. Install dependencies:
   ```bash
   pnpm install
   ```

4. Push to GitHub:
   ```bash
   git add .
   git commit -m "Initial commit: Kitchen pricing app"
   git push origin main
   ```

### Step 2: Deploy to Vercel

1. Go to [vercel.com](https://vercel.com)
2. Click "New Project"
3. Import your GitHub repository
4. Vercel will auto-detect the project type
5. Click "Deploy"

**That's it!** Vercel will automatically:
- Install dependencies
- Build the project
- Deploy to a live URL

### Environment Variables (Optional)

If you want to use backend features (database, storage), add these to Vercel:

1. Go to Project Settings → Environment Variables
2. Add:
   - `DATABASE_URL`: Your database connection string (if using database)
   - `JWT_SECRET`: Session signing secret
   - Any other `.env` variables

### Project Structure

```
kitchen-pricing-app/
├── client/                    # React frontend
│   ├── src/
│   │   ├── pages/            # Page components
│   │   ├── components/       # Reusable components
│   │   ├── lib/              # Utilities & types
│   │   ├── contexts/         # React contexts
│   │   └── index.css         # Global styles
│   └── index.html
├── server/                    # Express backend + tRPC
│   ├── _core/                # Framework core
│   ├── routers.ts            # tRPC routes
│   ├── db.ts                 # Database queries
│   └── storage.ts            # S3 storage
├── drizzle/                   # Database schema
├── shared/                    # Shared types
├── package.json
├── vite.config.ts
└── tsconfig.json
```

### Key Features

✅ **5-Step Kitchen Quotation Wizard**
- Dimensions input
- Material selection (5 types)
- Accessories with quantities
- Appliances selection
- Summary with profit/discount

✅ **10 Pre-designed Kitchen Galleries**
- Modern Minimalist
- Classic Wood
- Contemporary Dark
- Luxury Marble
- Industrial Modern
- Rustic Farmhouse
- Scandinavian Light
- Mediterranean
- Two-Tone
- Luxury Island

✅ **Admin Features**
- Password-protected profit/discount controls
- Customizable pricing for all materials, accessories, appliances
- Labor rate and minimum adjustable
- Currency selection (AED, USD, SAR, etc.)

✅ **Quotation Management**
- Save quotations with client info
- Export to PDF
- Reload past quotations
- Material samples gallery

### Customization

#### Change Currency
Edit `client/src/lib/defaultConfig.ts`:
```typescript
export const DEFAULT_PRICING_CONFIG: PricingConfig = {
  currency: 'AED', // Change to 'USD', 'SAR', 'EUR', etc.
  // ... rest of config
};
```

#### Add New Materials
Edit `client/src/lib/defaultConfig.ts`:
```typescript
materials: [
  { id: 'mdf', name: 'MDF', pricePerSqm: 312 },
  { id: 'your_material', name: 'Your Material', pricePerSqm: 500 },
],
```

#### Modify Pricing
1. Open the app
2. Go to "Price Settings"
3. Adjust all prices without coding
4. Changes save automatically

### Troubleshooting

**Build fails on Vercel:**
- Check `package.json` has all dependencies
- Verify `pnpm` is set as package manager in Vercel settings
- Check for TypeScript errors: `pnpm check`

**App loads but shows blank page:**
- Check browser console for errors (F12)
- Verify all environment variables are set
- Clear browser cache and reload

**Prices not saving:**
- Check browser localStorage is enabled
- Try clearing browser cache
- Verify no browser extensions blocking storage

### Local Development

```bash
# Install dependencies
pnpm install

# Start dev server (runs on http://localhost:5173)
pnpm dev

# Build for production
pnpm build

# Run tests
pnpm test

# Type checking
pnpm check
```

### Admin Password

**Default:** `admin123`

Change it in the app:
1. Go to "Price Settings"
2. Click "Change Admin Password"
3. Enter current password and new password

### Support

For issues or questions:
1. Check the debugging guide in the skill: `/home/ubuntu/skills/kitchen-pricing-builder/references/debugging-guide.md`
2. Review customization examples: `/home/ubuntu/skills/kitchen-pricing-builder/references/customization-examples.md`

### License

This project is provided as-is for your business use.
