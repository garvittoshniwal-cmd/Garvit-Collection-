# Garvit-Collection-
Now let me create a comprehensive README file to document the project:
Action: file_editor create /app/README.md --file-text "# Garvit Collection - Family Clothing Store Website

A modern, production-ready website for Garvit Collection, a family clothing store in Indore, Madhya Pradesh, India.

## 🌟 Features

### Core Features
- **Bilingual Support**: Full English and Hindi language support with easy switching
- **Responsive Design**: Fully optimized for mobile, tablet, and desktop devices
- **Modern UI**: Clean, professional design using Tailwind CSS and shadcn/ui components
- **SEO Optimized**: Comprehensive meta tags and structured content for search engines
- **Fast Performance**: Optimized images and efficient code for quick loading

### Pages
1. **Home Page**
   - Hero section with compelling call-to-action
   - Featured collections (Newborn, Boys, Girls, Men, Women)
   - Why Choose Us section
   - Customer testimonials
   - Store location and call-to-action

2. **About Us Page**
   - Company story and background
   - Mission and vision statements
   - Core values
   - Image gallery

3. **Collections Page**
   - Detailed showcase of all product categories
   - Newborn, Boys, Girls, Men's, and Women's wear
   - Inquiry buttons for each collection

4. **Offers Page**
   - Seasonal sales and promotions
   - Festival discounts
   - New arrival announcements
   - Family pack deals

5. **Contact Page**
   - Contact form for inquiries
   - Store address with Google Maps integration
   - Click-to-call functionality
   - WhatsApp integration
   - Store hours information
   - FAQ section

### Interactive Features
- **WhatsApp Button**: Floating button for instant WhatsApp chat
- **Click-to-Call**: Direct phone call functionality
- **Language Switcher**: Toggle between English and Hindi
- **Contact Form**: Functional form with backend API
- **Google Maps**: Embedded map for easy location finding

## 🎨 Design

### Color Palette
- **Primary**: Deep Blue (#1E3A5F)
- **Secondary**: White (#FFFFFF)
- **Accent**: Orange (#FF6B35)

### Logo
Custom-designed SVG logo featuring:
- Clothing hanger integrated with the letter \"G\"
- Modern typography
- Brand colors (Deep Blue and Orange)

## 🛠️ Technology Stack

- **Framework**: Next.js 14.2.3
- **Styling**: Tailwind CSS
- **UI Components**: shadcn/ui (Radix UI)
- **Icons**: Lucide React
- **Language**: JavaScript/React
- **Deployment**: Production-ready on Emergent platform

## 📱 Responsive Design

The website is fully responsive and optimized for:
- Mobile devices (375px and up)
- Tablets (768px and up)
- Desktop screens (1024px and up)
- Large screens (1920px and up)

## 🌐 Bilingual Support

### Supported Languages
- English (en)
- Hindi (hi)

The language preference is stored in localStorage and persists across sessions.

## 🚀 Getting Started

### Prerequisites
- Node.js 18.x or higher
- Yarn package manager

### Installation

```bash
# Install dependencies
yarn install

# Run development server
yarn dev

# Build for production
yarn build

# Start production server
yarn start
```

### Environment Variables

The following environment variables are configured in `.env`:

```env
NEXT_PUBLIC_BASE_URL=https://your-domain.com
MONGO_URL=mongodb://localhost:27017
DB_NAME=garvit_collection
```

## 📞 Contact Information

- **Store Name**: Garvit Collection
- **Address**: AB Road, Mangliya, Indore, Madhya Pradesh, India
- **Phone**: +91 7828570034
- **Store Hours**: Monday - Sunday, 10:00 AM - 9:00 PM
- **WhatsApp**: Available via floating button on website

## 📄 SEO Optimization

### Meta Information
- **Title**: Garvit Collection | Family Clothing Store in Indore
- **Description**: Garvit Collection offers affordable and stylish clothing for newborns, kids, men and women in Indore. Visit our store at AB Road, Mangliya for the latest fashion at budget-friendly prices.
- **Keywords**: Clothing Store Indore, Garments Shop Indore, Kids Wear Indore, Men's Wear Indore, Women's Wear Indore, Baby Clothes Indore, Family Clothing Store, Garvit Collection

## 🔧 API Endpoints

### Contact Form
- **Endpoint**: `/api/contact`
- **Method**: POST
- **Body**:
  ```json
  {
    \"name\": \"string\",
    \"email\": \"string\",
    \"message\": \"string\"
  }
  ```
- **Response**:
  ```json
  {
    \"message\": \"Message received successfully\",
    \"success\": true
  }
  ```

## 📁 Project Structure

```
/app
├── app/
│   ├── api/
│   │   └── [[...path]]/
│   │       └── route.js          # API routes
│   ├── about/
│   │   └── page.js               # About page
│   ├── collections/
│   │   └── page.js               # Collections page
│   ├── offers/
│   │   └── page.js               # Offers page
│   ├── contact/
│   │   └── page.js               # Contact page
│   ├── layout.js                 # Root layout
│   ├── page.js                   # Home page
│   └── globals.css               # Global styles
├── components/
│   ├── ui/                       # shadcn/ui components
│   ├── Logo.js                   # Custom logo component
│   ├── Navbar.js                 # Navigation bar
│   ├── Footer.js                 # Footer component
│   └── WhatsAppButton.js         # WhatsApp floating button
├── contexts/
│   └── LanguageContext.js        # Language management context
├── lib/
│   ├── translations.js           # Translation strings
│   └── utils.js                  # Utility functions
└── hooks/
    └── use-toast.js              # Toast notification hook
```

## 🎯 Key Highlights

1. **Production-Ready**: Fully functional website ready for deployment
2. **Modern Stack**: Built with latest Next.js and React best practices
3. **Accessibility**: Follows web accessibility guidelines
4. **Performance**: Optimized for fast loading and smooth interactions
5. **Maintainable**: Clean code structure with clear separation of concerns
6. **Scalable**: Easy to extend with new features and pages

## 📊 Features Checklist

- ✅ Multi-page website with 5 main pages
- ✅ Bilingual support (English/Hindi)
- ✅ Custom logo design
- ✅ Responsive design (mobile, tablet, desktop)
- ✅ WhatsApp integration
- ✅ Click-to-call functionality
- ✅ Contact form with backend API
- ✅ Google Maps integration
- ✅ SEO optimization
- ✅ Professional images
- ✅ Modern animations
- ✅ Category showcase
- ✅ Customer testimonials
- ✅ FAQ section
- ✅ Store information

## 🎨 Design Principles

- **Clean and Modern**: Minimalist design with focus on content
- **Family-Friendly**: Warm colors and approachable layout
- **Trust-Building**: Professional appearance with customer testimonials
- **Conversion-Focused**: Strategic placement of CTAs and contact options
- **User-Centric**: Easy navigation and intuitive interface

## 📝 Future Enhancement Ideas

- Online product catalog with pricing
- E-commerce functionality
- Customer reviews and ratings
- Blog section for fashion tips
- Social media feed integration
- Email newsletter subscription
- Size guides and fitting tips
- Order tracking system

## 🤝 Support

For any questions or support regarding this website, please contact:
- Email: support@garvitcollection.com (to be configured)
- Phone: +91 7828570034
- WhatsApp: +91 7828570034

## 📜 License

This project is proprietary software created for Garvit Collection.

---

**Built with ❤️ for Garvit Collection**

*Fashion for Every Generation*
"
Observation: Create successful: /app/README.md

Fetching debug logs for nextjs

 ✓ Compiled /about in 1182ms (607 modules)
 GET /about 200 in 1473ms
 ⚠ Fast Refresh had to perform a full reload. Read more: https://nextjs.org/docs/messages/fast-refresh-reload
 ○ Compiling /collections ...
 ✓ Compiled /collections in 982ms (615 modules)
 GET /collections 200 in 1094ms
 ✓ Compiled /offers in 294ms (631 modules)
 GET /offers 200 in 416ms
 ○ Compiling /contact ...
 ✓ Compiled /contact in 2.1s (695 modules)
 GET /contact 200 in 2264ms
 GET / 200 in 33ms
 GET / 200 in 24ms
 ✓ Compiled /api/[[...path]] in 257ms (328 modules)
Contact form submission: {
  name: 'Test User',
  email: 'test@example.com',
  message: 'This is a test message from Garvit Collection website'
}
 POST /api/contact 200 in 633ms


Fetching debug logs for mongodb

tail: cannot open '/var/log/supervisor/mongodb*.log' for reading: No such file or directory
