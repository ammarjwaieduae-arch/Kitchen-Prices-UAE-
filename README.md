# Kitchen Pricing Estimation App

A professional web application for kitchen and joinery companies to create quotations based on dimensions, materials, accessories, and appliances. Built with React, TypeScript, TailwindCSS, and Express backend.

## Features

### 🎯 Core Estimator
- **5-Step Wizard**: Intuitive step-by-step quotation process
- **Dimension Input**: Total length, wall cabinet height, base depth, tall units
- **Material Selection**: MDF, HPL, Acrylic, Aluminum, Veneer
- **Countertop Options**: Granite, Quartz, Marble, Porcelain
- **Accessories**: Hinges, drawer channels, lift-up mechanisms, cutlery trays, LED lighting, glass doors, island units
- **Appliances**: Hob, hood, oven, microwave, sink, mixer tap
- **Real-time Calculations**: Live cost summary with instant updates

### 🏗️ Design Gallery
- **10 Pre-designed Kitchens**: Professional kitchen designs with material recommendations
- **One-Click Selection**: Auto-populate quotation with design specifications
- **Material Samples**: Browse color swatches and finishes

### 👨‍💼 Admin Controls
- **Password Protected**: Hide profit margins and discounts from customers
- **Price Settings**: Adjust all pricing without coding
- **Profit Margin**: Configurable percentage markup
- **Discount Options**: Percentage or fixed amount discounts
- **Labor Rates**: Customizable labor cost and minimum

### 📄 Quotation Management
- **PDF Export**: Professional A4 quotation documents
- **Save Quotations**: Store client projects for future reference
- **Reload Quotations**: Quick access to past projects
- **Client Information**: Store client name and project name

### 💰 Pricing Features
- **Material-based Pricing**: Price per square meter for materials
- **Accessory Pricing**: Unit pricing for individual items
- **Appliance Pricing**: Fixed prices for appliances
- **Labor Calculation**: Percentage of material cost with minimum
- **Currency Support**: AED, USD, SAR, EUR, and more
- **Cost Breakdown**: Transparent pricing display (admin only)

## Tech Stack

- **Frontend**: React 19 + TypeScript + TailwindCSS 4
- **Backend**: Express + tRPC 11
- **Database**: MySQL/TiDB (optional)
- **Storage**: S3 (optional)
- **PDF Export**: jsPDF + html2canvas
- **State Management**: React Context + localStorage
- **Build Tool**: Vite

## Quick Start

### Local Development

```bash
# Install dependencies
pnpm install

# Start dev server (http://localhost:5173)
pnpm dev

# Build for production
pnpm build

# Run tests
pnpm test

# Type checking
pnpm check
```

### Deploy to Vercel

1. Push to GitHub
2. Connect repository to Vercel
3. Vercel auto-detects and deploys
4. Done! 🚀

See `DEPLOYMENT_GUIDE.md` for detailed instructions.

## Configuration

### Change Currency

Edit `client/src/lib/defaultConfig.ts`:

```typescript
export const DEFAULT_PRICING_CONFIG: PricingConfig = {
  currency: 'AED', // Change to 'USD', 'SAR', 'EUR', etc.
  // ... rest of config
};
```

### Add New Materials

Edit `client/src/lib/defaultConfig.ts`:

```typescript
materials: [
  { id: 'mdf', name: 'MDF', pricePerSqm: 312 },
  { id: 'hpl', name: 'HPL', pricePerSqm: 440 },
  // Add new material:
  { id: 'solid_wood', name: 'Solid Wood', pricePerSqm: 1200 },
],
```

### Modify Pricing

1. Open the app
2. Go to **Price Settings**
3. Adjust all prices
4. Changes save automatically to localStorage

### Admin Password

**Default:** `admin123`

Change in **Price Settings** → **Admin Password**

## Pricing Formula

```
Material Cost = Area × Material Price per m²
Countertop Cost = Area × Countertop Price per m²
Accessories Cost = Σ(Quantity × Unit Price)
Appliances Cost = Σ(Selected Prices)
Subtotal = Material + Countertop + Accessories + Appliances
Labor Cost = max(Subtotal × Labor%, Labor Minimum)
Total Before Margin = Subtotal + Labor
Profit Amount = Total Before Margin × Profit%
Total Before Discount = Total Before Margin + Profit
Discount Amount = Total Before Discount × Discount%
Final Price = Total Before Discount - Discount
```

## Project Structure

```
kitchen-pricing-app/
├── client/                           # React frontend
│   ├── src/
│   │   ├── pages/
│   │   │   ├── Home.tsx             # Main estimator page
│   │   │   ├── Settings.tsx         # Price configuration
│   │   │   ├── MaterialSamples.tsx  # Color gallery
│   │   │   └── SavedQuotations.tsx  # Quotation history
│   │   ├── components/
│   │   │   ├── Layout.tsx           # Sidebar navigation
│   │   │   ├── CostSummary.tsx      # Live cost panel
│   │   │   ├── KitchenDesignGallery.tsx
│   │   │   ├── PasswordModal.tsx    # Admin auth
│   │   │   └── steps/               # 5-step wizard
│   │   ├── contexts/
│   │   │   └── PricingContext.tsx   # Global state
│   │   ├── lib/
│   │   │   ├── types.ts             # TypeScript types
│   │   │   ├── defaultConfig.ts     # Pricing data
│   │   │   ├── calculations.ts      # Cost logic
│   │   │   ├── kitchenDesigns.ts    # 10 designs
│   │   │   └── pdfExport.ts         # PDF generation
│   │   └── index.css                # Global styles
│   └── index.html
├── server/                           # Express backend
│   ├── _core/                       # Framework core
│   ├── routers.ts                   # tRPC routes
│   ├── db.ts                        # Database queries
│   ├── storage.ts                   # S3 storage
│   └── index.ts                     # Server entry
├── drizzle/                         # Database schema
├── shared/                          # Shared types
├── package.json
├── vite.config.ts
├── tsconfig.json
└── DEPLOYMENT_GUIDE.md              # Vercel deployment guide
```

## Browser Support

- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Performance

- **Bundle Size**: ~370 KB (gzipped: ~105 KB)
- **Load Time**: < 2 seconds
- **Calculations**: Real-time (< 100ms)
- **PDF Export**: < 5 seconds

## Troubleshooting

### App shows blank page
- Check browser console (F12)
- Clear cache and reload
- Verify JavaScript is enabled

### Prices not saving
- Check localStorage is enabled
- Clear browser cache
- Try incognito/private mode

### PDF export fails
- Check browser has jsPDF loaded
- Verify all data is filled in
- Try different browser

### Design gallery not populating
- Verify design data in `kitchenDesigns.ts`
- Check browser console for errors
- Clear localStorage and reload

## License

This project is provided as-is for your business use.

---

**Built with ❤️ for kitchen and construction companies**
