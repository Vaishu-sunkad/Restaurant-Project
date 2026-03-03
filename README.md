# Restaurant Management System

A comprehensive restaurant management system built with Python, Streamlit, and MongoDB.

## Features

- **Menu Management**: Add, update, and delete menu items
- **Order Management**: Process customer orders efficiently
- **Inventory Tracking**: Monitor stock levels and ingredients
- **Customer Management**: Handle customer information and preferences
- **Dashboard**: Real-time analytics and reporting
- **User Authentication**: Secure login system for staff

## Tech Stack

- **Backend**: Python
- **Frontend**: Streamlit
- **Database**: MongoDB
- **Authentication**: Streamlit session management

## Installation

### Prerequisites

- Python 3.8+
- MongoDB installed and running
- Git

### Setup Instructions

1. **Clone the repository**
   ```bash
   git clone https://github.com/Vaishu-sunkad/Restaurant-Project.git
   cd Restaurant-Project
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Set up MongoDB**
   - Make sure MongoDB is running on your system
   - The application connects to MongoDB on `localhost:27017`
   - A database named `restaurant_db` will be created automatically

4. **Run the application**
   ```bash
   streamlit run restaurant/app.py
   ```

## Project Structure

```
Restaurant-Project/
├── restaurant/                 # Main application directory
│   ├── app.py                 # Main Streamlit application
│   ├── database/              # Database connection and models
│   ├── pages/                 # Multi-page application components
│   └── utils/                 # Utility functions
├── requirements.txt           # Python dependencies
├── .gitignore                # Git ignore file
├── check_mongo.py            # MongoDB connection test
├── clean_app.py              # Application cleanup utilities
├── test_db.py                # Database tests
├── test_streamlit.py         # Streamlit tests
└── README.md                 # This file
```

## Usage

1. **Start the application**: Run the Streamlit app using the command above
2. **Navigate through pages**: Use the sidebar to access different features
3. **Manage menu items**: Add, edit, or remove dishes from the menu
4. **Process orders**: Handle customer orders and track their status
5. **View analytics**: Monitor sales, popular items, and restaurant performance

## Database Schema

The application uses MongoDB with the following collections:

- **users**: Staff user accounts and permissions
- **menu_items**: Restaurant menu with pricing and categories
- **orders**: Customer orders and order details
- **customers**: Customer information and order history
- **inventory**: Stock levels and ingredient tracking

## Testing

Run the test files to verify functionality:

```bash
# Test database connection
python test_db.py

# Test Streamlit components
python test_streamlit.py

# Check MongoDB connection
python check_mongo.py
```

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request


## Acknowledgments

- Streamlit team for the amazing framework
- MongoDB for the robust database solution
- The open-source community for inspiration and tools
