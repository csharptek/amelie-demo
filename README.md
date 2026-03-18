# DocBook - Doctor Appointment Booking MVP Prototype

A fully interactive, clickable mobile prototype for a doctor appointment booking app. Built with vanilla HTML/CSS/JS. Deploy to Vercel in under 1 minute.

## 🎯 Features

### 4 Core Interactive Screens:

1. **Login Screen** ✓
   - Email/password authentication
   - Beautiful gradient design
   - Quick demo credentials: `patient@docbook.com` / `demo1234`

2. **Doctor List Screen** ✓
   - Browse available doctors
   - Search functionality
   - Filter by specialty (Cardiology, Dentistry, Pediatrics)
   - Doctor cards with rating, reviews, and experience

3. **Doctor Detail Screen** ✓
   - Full doctor profile
   - Bio and qualifications
   - Available appointment slots (clickable)
   - Consultation fee display

4. **Booking Confirmation** ✓
   - Patient information form
   - Booking summary
   - Appointment confirmation with ID
   - Success screen with booking details

### Mobile Features:
- ✅ Native mobile design (iOS-style)
- ✅ Smooth screen transitions
- ✅ Touch-friendly buttons and interactions
- ✅ Responsive layout
- ✅ Clean, modern healthcare aesthetic
- ✅ Mock doctor data (4 doctors with varied specialties)

## 📱 Live Demo

The prototype simulates a complete booking flow in under 2 minutes:

1. **Login** → Use demo credentials
2. **Browse Doctors** → Tap any doctor card
3. **View Details** → Check availability
4. **Select Slot** → Tap an appointment time
5. **Confirm Booking** → Fill in details
6. **Success** → See confirmation screen

## 🚀 Deploy to Vercel

### Option 1: Via Git (Fastest)

```bash
# 1. Initialize git repository
git init
git add .
git commit -m "Initial commit"

# 2. Create GitHub repo and push
git remote add origin https://github.com/YOUR_USERNAME/docbook-prototype.git
git branch -M main
git push -u origin main

# 3. Deploy via Vercel
# Go to https://vercel.com/new and import your GitHub repository
# Select this repository and click "Deploy"
```

### Option 2: Via Vercel CLI

```bash
# 1. Install Vercel CLI
npm install -g vercel

# 2. Deploy
vercel

# Follow the prompts and your site will be live in seconds
```

### Option 3: Via Vercel Website

1. Go to [vercel.com](https://vercel.com)
2. Click "New Project"
3. Select "Import Git Repository" or upload folder
4. Click "Deploy"
5. Your live URL appears instantly

## 📁 Project Structure

```
docbook-prototype/
├── index.html          # Main prototype (all screens + logic)
├── package.json        # NPM configuration
├── vercel.json         # Vercel deployment config
└── README.md          # This file
```

## 🎨 Design Details

### Color Scheme:
- **Primary Green**: `#0F6E56` (Trust, Healthcare)
- **Accent Orange**: `#E85A30` (Action, CTA)
- **Light Background**: `#f8f9fa`
- **White Cards**: Clean, minimal aesthetic

### Typography:
- System fonts (SF Pro, Segoe UI, Roboto)
- Clear hierarchy with 14px-28px font sizes
- 600px weight for headers, 400 for body

### Mobile Frame:
- iPhone X style frame (375px × 812px)
- Rounded corners with notch simulation
- Status bar with time and signal

## 🔧 Customization

### Add More Doctors:
Edit the `doctors` array in `<script>` section:

```javascript
const doctors = [
    {
        id: 5,
        name: 'Dr. Your Name',
        specialty: 'Your Specialty',
        experience: '10 years',
        rating: 4.8,
        reviews: 100,
        avatar: '👨‍⚕️',
        bio: 'Your bio here...',
        slots: ['10:00 AM', '2:00 PM']
    }
];
```

### Change Colors:
Edit CSS variables at the top:

```css
:root {
    --primary: #0F6E56;      /* Change to your color */
    --accent: #E85A30;
    --bg: #f8f9fa;
}
```

### Modify Fees:
Search for `₹500` in the HTML and replace with your fee.

## 📊 What This Demonstrates

✅ **User Experience Design** - Smooth, intuitive flow  
✅ **Mobile-First Thinking** - Built for small screens  
✅ **Interactive Prototype** - Fully clickable, no external libraries  
✅ **State Management** - Selecting doctors, slots, booking data  
✅ **Clean Code** - Well-organized HTML/CSS/JS  
✅ **Production Ready** - Can be deployed immediately  

## 🎯 Next Steps

### To Build the Real App (React Native):
1. Use this prototype as the design reference
2. Follow the 3-week sprint plan from the PDF
3. Convert screens to React Native components
4. Connect to backend API (replace mock data)
5. Add push notifications and telemedicine features

### To Deploy with Backend:
1. Create API endpoints (auth, doctors, bookings)
2. Replace mock data with API calls
3. Add payment integration (Razorpay, Stripe)
4. Connect to real doctor database
5. Add SMS/email notifications

## 📞 Support

Questions about the prototype? This is a static HTML site, so:
- View source in browser (Cmd/Ctrl + U)
- No build process required
- Pure vanilla JavaScript (no frameworks)
- Works offline once loaded

## 📜 License

MIT - Use freely for personal or commercial projects.

---

**Built with ❤️ by CSharpTek**  
Doctor Appointment Booking MVP - 2024
