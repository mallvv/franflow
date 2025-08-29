# FranFlow - Franchise Operations Management Platform

A comprehensive, mobile-first SaaS application for managing franchise systems with an intuitive interface designed for power users on laptops and desktops.

## 🚀 Features

### 1. Master Dashboard
- **KPI Cards**: Revenue, leads, labor %, conversion rate, enrollment, failed payments
- **Interactive Charts**: Revenue trends, labor costs, lead sources
- **Recent Activity Feed**: Real-time updates and notifications
- **Quick Actions**: Common tasks accessible from dashboard

### 2. Lead Pipeline Management
- **Kanban Board**: Visual drag-and-drop interface with 5 stages
- **Lead Tracking**: Full lead details with assigned LDR and stage duration
- **Advanced Filtering**: Location, date range, source, assigned to
- **Conversion Funnel**: Real-time metrics and analytics
- **Bulk Actions**: Manage multiple leads simultaneously

### 3. Labor & Gross Management
- **Data Tables**: Sortable columns with color-coded labor thresholds
- **Summary Metrics**: Total revenue, labor costs, average labor %, margins
- **Expandable Rows**: Detailed class information
- **Export Options**: PDF, Excel, CSV formats

### 4. Payment Tracking & Reports
- **Report Types**: P&L statements, royalties, failed payments, subscriptions
- **Financial Analytics**: Comprehensive financial data and insights
- **Date Range Selection**: Flexible reporting periods
- **Multi-format Export**: PDF, Excel, CSV options

### 5. Summer Camp Module
- **Calendar View**: Visual camp session scheduling
- **Session Management**: Details, roster, waitlist, payments
- **Registration Forms**: Streamlined participant enrollment
- **Capacity Tracking**: Real-time availability indicators

### 6. Employee Time Tracking
- **Status Overview**: Currently working, off duty, on break
- **Timesheet Management**: Comprehensive time tracking
- **Employee Roster**: Search and filter capabilities
- **Payroll Export**: HR and accounting integration

## 🎨 Design Features

- **Professional Enterprise Aesthetics**: Clean whites, grays with #5e72e4 primary accent
- **Responsive Layout**: CSS Grid and Flexbox for optimal data density
- **Mobile-First Approach**: Optimized for laptop/desktop use
- **Interactive Elements**: Hover states, tooltips, smooth transitions
- **Accessibility**: Keyboard navigation, focus states, screen reader support

## 🛠️ Technical Specifications

### Frontend Technologies
- **HTML5**: Semantic markup with accessibility features
- **CSS3**: Modern CSS with CSS Grid, Flexbox, and CSS Variables
- **JavaScript (ES6+)**: Vanilla JS with modern browser APIs
- **Font Awesome**: Comprehensive icon library
- **Responsive Design**: 1920x1080 resolution with responsive scaling

### Browser Support
- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

### Performance Features
- **Debounced Events**: Optimized resize and scroll handling
- **Lazy Loading**: Efficient resource management
- **CSS Optimization**: Minimal repaints and reflows
- **JavaScript Optimization**: Event delegation and efficient DOM manipulation

## 📱 Responsive Design

- **Desktop (1200px+)**: Full sidebar, multi-column layouts
- **Tablet (768px-1199px)**: Collapsible sidebar, adjusted grids
- **Mobile (≤767px)**: Hidden sidebar, single-column layouts, mobile menu

## 🚀 Getting Started

### Prerequisites
- Modern web browser
- Local development server (optional)

### Installation
1. Clone or download the project files
2. Open `index.html` in your web browser
3. For development, use a local server (e.g., Live Server in VS Code)

### File Structure
```
FranFlow/
├── index.html          # Main HTML file
├── styles.css          # Comprehensive CSS styles
├── script.js           # JavaScript functionality
├── README.md           # Project documentation
└── requirements/       # Project requirements
    ├── FranFlow_App_ Requirements.pptx.txt
    └── FranFlow_Requirements_Document.docx.md
```

## 🎯 Usage Guide

### Navigation
- **Sidebar**: Collapsible left navigation with all modules
- **Breadcrumbs**: Clear navigation path indication
- **Top Bar**: Location selector, notifications, user profile

### Keyboard Shortcuts
- `Ctrl/Cmd + K`: Focus search input
- `Ctrl/Cmd + B`: Toggle sidebar
- `Escape`: Close modals

### Data Management
- **Sorting**: Click column headers to sort data
- **Filtering**: Use filter bars and dropdowns
- **Search**: Real-time search across employee lists
- **Export**: Multiple format options for reports

## 🔧 Customization

### Color Scheme
The platform uses CSS custom properties for easy theming:
```css
:root {
    --primary-color: #5e72e4;
    --secondary-color: #f5365c;
    --success-color: #2dce89;
    --warning-color: #fb6340;
    --danger-color: #f5365c;
    --info-color: #11cdef;
}
```

### Layout Adjustments
- Modify CSS Grid templates for different screen sizes
- Adjust sidebar width in CSS variables
- Customize breakpoints for responsive design

## 📊 Data Integration

### CRM Integration
- Salesforce, HubSpot, Zoho compatibility
- Two-way data synchronization
- Real-time updates between systems

### Export Formats
- **PDF**: Professional reports and statements
- **Excel**: Data analysis and manipulation
- **CSV**: Database import and integration

## 🔒 Security Features

- **Input Validation**: Form validation and sanitization
- **XSS Prevention**: Secure content rendering
- **CSRF Protection**: Form submission security
- **Access Control**: Role-based permissions (framework dependent)

## 🚀 Future Enhancements

### Phase 2 Features
- **AI-Powered Insights**: Predictive analytics and recommendations
- **Advanced Reporting**: Custom report builder
- **Mobile App**: Native iOS and Android applications
- **API Integration**: RESTful API for third-party integrations

### Planned Modules
- **Inventory Management**: Equipment and supplies tracking
- **Customer Portal**: Self-service customer interface
- **Advanced Analytics**: Business intelligence dashboard
- **Multi-language Support**: International franchise support

## 🤝 Contributing

### Development Guidelines
- Follow existing code structure and naming conventions
- Use semantic HTML and accessible design patterns
- Maintain responsive design principles
- Test across multiple browsers and devices

### Code Quality
- Clean, readable code with proper comments
- Consistent formatting and indentation
- Performance optimization for large datasets
- Accessibility compliance (WCAG 2.1 AA)

## 📝 License

This project is proprietary software developed for FranFlow franchise operations management.

## 📞 Support

For technical support or feature requests, please contact the development team.

---

**FranFlow** - Smarter Franchise Operations

*Built with modern web technologies for optimal performance and user experience.*
