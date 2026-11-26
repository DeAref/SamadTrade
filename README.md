# SamadTrade

SamadTrade is a food trading application that allows users to buy and sell food items using QR codes. The system provides separate interfaces for employees (sellers) and customers (buyers) with secure authentication and wallet management.

## Features

### User Roles
- **Employees/Sellers**: Can add food items with QR codes for sale
- **Customers/Buyers**: Can browse and purchase available food items
- **Admin**: Manages the system and user accounts

### Core Functionality
- **QR Code Integration**: Employees upload QR codes when listing food items
- **Wallet System**: Customers maintain a digital wallet for purchases (default balance: 0)
- **College-Based Organization**: Users belong to specific colleges/organizations
- **Date-Based Filtering**: Browse available foods by date
- **Real-time Pricing**: Automatic price updates every minute

### Technical Components
- **Authentication**: Secure user registration and login with Identity framework
- **Database**: Entity Framework Core with SQL Server
- **Background Services**: Automatic price tracking and database maintenance
- **Image Processing**: QR code decoding functionality

## Getting Started

### Prerequisites
- .NET 8.0 SDK
- SQL Server
- Visual Studio or VS Code

### Installation
1. Clone the repository
2. Update connection string in `appsettings.json`
3. Run migrations: `dotnet ef database update`
4. Build and run: `dotnet run`

### Configuration
```json
{
  "ConnectionStrings": {
    "conncet": "your_connection_string_here"
  }
}
```

## Usage

### For Employees/Sellers
1. Register or login to the system
2. Navigate to Sell section
3. Upload QR code image of the food item
4. Fill in food details (name, date, college)
5. Submit to list food for sale

### For Customers/Buyers
1. Register or login to the system
2. Navigate to Buy section
3. Select date to view available foods
4. Choose food item to purchase
5. Confirm purchase (deducts from wallet balance)

## Database Schema

### Users Table
- Inherits from IdentityUser
- Additional fields: FirstName, LastName, College, Wallet (string)

### Sell Table
- Id (Primary Key)
- EmployeeUserId (Foreign Key to Users)
- CustomerUserId (Foreign Key to Users, nullable)
- FoodName
- QrCode (string data)
- IsSold (boolean)
- Date
- College

### Price Table
- Id (Primary Key)
- FoodPrice (integer)
- TimeStamp (datetime)

## Security
- Password hashing with ASP.NET Core Identity
- Role-based access control
- Session management with cookie authentication
- Input validation on all forms

## Contributing
1. Fork the repository
2. Create feature branch
3. Commit changes
4. Push to branch
5. Open pull request

## License
This project is licensed under the MIT License - see the LICENSE file for details.

## Support
For support, contact the development team or open an issue on GitHub.