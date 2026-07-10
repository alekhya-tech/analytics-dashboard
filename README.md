# 📊 Analytics Dashboard

A modern, responsive data analytics dashboard built with React, Vite, and Recharts. Perfect for displaying business metrics, sales data, and performance analytics.

## ✨ Features

- 📈 **Multiple Chart Types**: Line charts, bar charts, pie charts, and area charts
- 📱 **Fully Responsive**: Works seamlessly on desktop, tablet, and mobile devices
- 🎨 **Modern UI**: Built with Tailwind CSS with a professional dark theme
- ⚡ **Fast Performance**: Built with Vite for lightning-fast development
- 📊 **Sample Data**: Includes realistic sample data for testing
- 🎯 **KPI Cards**: Display key performance indicators at a glance
- 🔄 **Real-time Ready**: Easy to integrate with live data sources

## 🚀 Quick Start

### Prerequisites
- Node.js (v14 or higher)
- npm or yarn

### Installation

1. Clone the repository:
```bash
git clone https://github.com/alekhya-tech/analytics-dashboard.git
cd analytics-dashboard
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm run dev
```

The dashboard will open at `http://localhost:3000`

## 📦 Build for Production

```bash
npm run build
```

This creates an optimized production build in the `dist` folder.

## 📁 Project Structure

```
analytics-dashboard/
├── src/
│   ├── components/
│   │   └── Dashboard.jsx      # Main dashboard component
│   ├── App.jsx                # App root component
│   ├── main.jsx               # React entry point
│   └── index.css              # Tailwind CSS styles
├── index.html                 # HTML template
├── package.json               # Dependencies
├── vite.config.js             # Vite configuration
├── tailwind.config.js         # Tailwind CSS configuration
├── postcss.config.js          # PostCSS configuration
└── README.md                  # This file
```

## 📊 Dashboard Components

### KPI Cards
- **Total Revenue**: Displays total revenue with trend indicator
- **Total Users**: Shows user count with percentage change
- **Total Orders**: Order statistics with growth indicator
- **Conversion Rate**: Conversion metrics with trend

### Charts

1. **Revenue vs Target** (Line Chart)
   - Compares actual revenue against targets
   - Monthly breakdown with trend analysis

2. **User Activity** (Area Chart)
   - Shows hourly user activity patterns
   - Helps identify peak usage times

3. **Sales by Category** (Pie Chart)
   - Distribution of sales across categories
   - Percentage breakdown visualization

4. **Top Products** (Bar Chart)
   - Best-performing products
   - Sales performance comparison

## 🎨 Customization

### Adding New Charts

To add a new chart to the dashboard, follow this pattern in `Dashboard.jsx`:

```jsx
<ChartContainer title="Your Chart Title">
  <ResponsiveContainer width="100%" height={300}>
    {/* Your Recharts component */}
  </ResponsiveContainer>
</ChartContainer>
```

### Modifying Data

Edit the data arrays at the top of `Dashboard.jsx`:
- `revenueData`
- `userActivityData`
- `categoryData`
- `topProductsData`

### Changing Colors

Update the color values in the data arrays or modify the Tailwind CSS classes in the components.

## 🔌 API Integration

To connect to a real data source:

1. Replace the hardcoded data arrays with API calls
2. Use `useEffect` and `useState` to manage data:

```jsx
const [data, setData] = useState([])

useEffect(() => {
  fetchData()
}, [])

const fetchData = async () => {
  const response = await fetch('/api/analytics')
  const result = await response.json()
  setData(result)
}
```

## 📚 Technologies Used

- **React 18** - UI library
- **Vite** - Build tool and dev server
- **Recharts** - Charting library
- **Tailwind CSS** - Utility-first CSS framework
- **Lucide React** - Icon library

## 🌐 Deployment

### Deploy to Vercel

```bash
npm i -g vercel
vercel
```

### Deploy to GitHub Pages

1. Update `vite.config.js`:
```javascript
export default {
  base: '/analytics-dashboard/',
  // ... rest of config
}
```

2. Build and push to GitHub

## 📝 License

This project is open source and available under the MIT License.

## 🤝 Contributing

Contributions are welcome! Feel free to submit issues and enhancement requests.

## 📧 Support

For support, issues, or questions, please open an issue on GitHub.

---

Built with ❤️ using React and Recharts
