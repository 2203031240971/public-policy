# Government Policy Eligibility Portal

A comprehensive web application for checking eligibility for Indian government schemes using real Kaggle dataset with 3400+ government policies.

## Project Structure

```
public/
├── frontend/                 # Frontend application files
│   ├── index.html           # Main application page
│   ├── database_test.html   # Database testing page
│   └── assets/              # Static assets
│       ├── css/
│       │   └── styles.css   # Application styles
│       └── js/
│           └── script.js    # Main application logic
│
├── backend/                 # Backend data and processing
│   ├── data/                # Data files
│   │   └── enhanced_policy_database.js  # Processed government schemes data
│   └── scripts/             # Python data processing scripts
│       ├── load_dataset.py      # Kaggle dataset loader
│       ├── explore_dataset.py   # Dataset exploration
│       └── convert_dataset.py   # Data conversion to JavaScript
│
└── README.md               # This file
```

## Features

- **Real Government Data**: Integrated Kaggle dataset "jainamgada45/indian-government-schemes" with 3400+ schemes
- **Smart Eligibility Checking**: Advanced matching based on age, income, occupation, state, and gender
- **Enhanced Database**: 50 central + 433 state schemes processed from authentic government data
- **User-Friendly Interface**: Government portal design with accessibility features
- **Responsive Design**: Works on all devices

## Technology Stack

### Frontend
- **HTML5**: Semantic markup with accessibility features
- **CSS3**: Modern styling with government portal theme
- **JavaScript ES6+**: Interactive eligibility checking and form handling

### Backend Data Processing
- **Python**: Data processing and conversion
- **Pandas**: Data manipulation and analysis
- **Kagglehub**: Dataset loading from Kaggle

## Getting Started

### Prerequisites
- Web browser (Chrome, Firefox, Safari, Edge)
- Python 3.7+ (for data processing)
- Internet connection (for external fonts and icons)

### Running the Application

1. **Start a local server** (recommended):
   ```bash
   cd frontend
   python -m http.server 8080
   ```

2. **Open in browser**:
   ```
   http://localhost:8080/index.html
   ```

3. **Alternative**: Open `frontend/index.html` directly in your browser

### Testing the Database

1. **Database Test Page**:
   ```
   http://localhost:8080/database_test.html
   ```

2. **View Statistics**:
   - Total schemes: 496
   - Central schemes: 50+
   - State schemes: 433+
   - Coverage: All Indian states

## Data Processing

### Kaggle Dataset Integration

The application uses the "jainamgada45/indian-government-schemes" dataset:

1. **Load Dataset**:
   ```bash
   cd backend/scripts
   python load_dataset.py
   ```

2. **Explore Data**:
   ```bash
   python explore_dataset.py
   ```

3. **Convert to JavaScript**:
   ```bash
   python convert_dataset.py
   ```

### Data Structure

Each scheme includes:
- **Basic Info**: Name, type, ministry, amount
- **Eligibility**: Age, gender, income, occupation, state criteria
- **Details**: Benefits, documents, application process
- **Metadata**: Categories, tags, official websites

## Usage

1. **Fill the Form**:
   - Personal details (name, age, gender)
   - Location (state)
   - Demographics (category, income, occupation)

2. **Check Eligibility**:
   - Click "Check Eligibility" button
   - View matched schemes with explanations
   - See required documents and next steps

3. **Filter Results**:
   - Central vs State schemes
   - High-value benefits
   - By category

## API Structure

### User Profile Object
```javascript
{
  fullName: "String",
  age: Number,
  gender: "male|female|other",
  state: "state-code",
  category: "general|obc|sc|st",
  income: "below-1-lakh|1-3-lakh|3-5-lakh|5-8-lakh|above-8-lakh",
  occupation: "farmer|student|unemployed|self-employed|government-employee"
}
```

### Policy Object
```javascript
{
  name: "String",
  type: "String",
  amount: "String",
  description: "String",
  benefits: "String",
  eligibility: {
    age: {min: Number, max: Number},
    gender: ["String"],
    income: ["String"],
    occupation: ["String"],
    states: "all" | ["String"]
  },
  documents: ["String"],
  website: "URL",
  ministry: "String"
}
```

## Contributing

1. **Data Updates**: Update backend/scripts/ for new datasets
2. **Frontend Features**: Modify frontend/assets/ files
3. **Styling**: Update frontend/assets/css/styles.css
4. **Logic**: Enhance frontend/assets/js/script.js

## Government Compliance

- Uses authentic government scheme data
- Follows accessibility guidelines
- Implements government portal design standards
- Supports multiple languages (English/Hindi)

## License

This project is developed for educational and public service purposes using publicly available government data.

## Support

- **Helpline**: 1800-111-3434
- **Email**: info@policy.gov.in
- **Documentation**: See inline code comments

---

**Note**: This application provides guidance only. Please verify eligibility criteria on official government websites before applying for any scheme.# public-policy
