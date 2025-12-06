# Finance Tracker App

A modern, fully-featured finance tracking application built with React, Vite, Tailwind CSS, and Recharts.

## 🚀 Features

- **Add Transactions**: Easily add income and expense transactions with category, amount, and date
- **Transaction Management**: View all transactions in an organized table, delete transactions as needed
- **Financial Stats**: Real-time calculation of total income, total expense, and balance
- **Visual Charts**: 
  - Monthly overview bar chart showing income vs expense trends
  - Pie charts for income and expense breakdown by category
- **Transaction History**: Filter and view transactions by month
- **Persistent Storage**: All data is saved to browser LocalStorage
- **Responsive Design**: Works seamlessly on desktop, tablet, and mobile devices
- **Modern UI**: Clean and intuitive interface with Tailwind CSS

## 🛠 Tech Stack

- **React 19**: UI library
- **Vite**: Fast build tool and development server
- **React Router DOM**: Client-side routing
- **Tailwind CSS**: Utility-first CSS framework
- **Recharts**: React charting library
- **LocalStorage**: Browser-based data persistence

## 📦 Installation

1. Navigate to the project directory:
```bash
cd finance-tracker
```

2. Install dependencies:
```bash
npm install
```

## 🎯 Project Structure

```
src/
├── components/
│   ├── Finance/
│   │   ├── AddTransaction.jsx      # Form to add new transactions
│   │   ├── TransactionList.jsx     # Table displaying all transactions
│   │   ├── Stats.jsx               # Shows income, expense, balance cards
│   │   └── Charts.jsx              # Visualization using Recharts
│   └── Layout/
│       ├── Navbar.jsx              # Navigation bar
│       └── Footer.jsx              # Footer component
├── context/
│   └── FinanceContext.jsx          # Global state management with context API
├── pages/
│   ├── Home.jsx                    # Main page with all components
│   └── History.jsx                 # Monthly transaction history page
├── App.jsx                         # Main app component with routing
├── App.css                         # App-level styles
├── index.css                       # Global styles with Tailwind
└── main.jsx                        # Entry point
```

## 🚀 Running the App

Start the development server:
```bash
npm run dev
```

The app will be available at `http://localhost:5173`

Build for production:
```bash
npm run build
```

Preview production build:
```bash
npm run preview
```

## 📱 Usage

### Home Page
- **Add Transaction**: Fill in the form with type (income/expense), amount, category, and date
- **View Stats**: See your total income, total expense, and balance at a glance
- **View Charts**: Visual representation of your financial data by category and month
- **Manage Transactions**: See all transactions in a table with delete functionality

### History Page
- **Month Filter**: Select any month to view transactions for that period
- **Monthly Stats**: See income, expense, and balance for the selected month
- **Detailed List**: View all transactions from the selected month

## 💾 Data Storage

All transactions are automatically saved to the browser's LocalStorage. This means:
- Your data persists across browser sessions
- No backend server or database is required
- Data is stored locally on your device

## 🎨 Customization

### Color Scheme
The app uses Tailwind CSS with a clean color palette:
- Primary: Blue (#3b82f6)
- Success: Green (#10b981)
- Error: Red (#ef4444)
- Background: Gray (#f8f9fa)

Modify colors in component files by changing Tailwind class names.

### Categories
You can add any category name when entering a transaction. The app will automatically track and display statistics by category.

## 🔧 Configuration

### Tailwind Config
Located in `tailwind.config.js` - customize theme colors, spacing, and other Tailwind settings here.

### Vite Config
Located in `vite.config.js` - configure build options and dev server settings.

## 📄 License

This project is open source and available for personal and commercial use.

## 🤝 Contributing

Feel free to fork this project and submit pull requests for any improvements.

## 💡 Future Enhancements

Potential features to add:
- Export data to CSV/PDF
- Recurring transactions
- Budget goals
- Receipt image upload
- Multi-currency support
- Tax category tracking
- Data backup to cloud
