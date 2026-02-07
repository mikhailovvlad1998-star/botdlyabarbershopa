# Telegram Bot for Barber Shop Booking

A Python-based Telegram bot for managing appointments at a barber shop. The bot allows customers to book appointments, view their bookings, and cancel reservations while providing administrators with booking statistics.

## Features

- **Booking System**: Customers can book appointments by selecting services, masters, dates, and times
- **Real-time Availability**: Shows busy/free time slots for selected masters
- **User Management**: Tracks user bookings and allows cancellation
- **Admin Notifications**: Sends notifications to admin when new bookings are made
- **Statistics Dashboard**: Provides booking statistics for administrators
- **Multi-language Interface**: Russian interface for local market

## Architecture

The bot uses:
- **Python** with **python-telegram-bot** library
- **SQLite** database for storing bookings, services, and masters
- **Flask** web server (for health checks)
- **Threading** for concurrent operations

## Database Schema

The bot uses SQLite with three main tables:
- `services`: Stores available services (haircuts, beard trimming, etc.)
- `masters`: Stores barbers and their specialties
- `bookings`: Stores appointment bookings with status tracking

## Configuration

### Environment Variables
- `BOT_TOKEN`: Your Telegram bot token from [@BotFather](https://t.me/BotFather)

### Admin Configuration
- `ADMIN_CHAT_ID`: Administrator's Telegram ID for receiving notifications (default: 1137117517)

## Setup Instructions

### Prerequisites
- Python 3.7+
- Telegram Bot Token

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd <repository-name>
```

2. Install dependencies:
```bash
pip install python-telegram-bot flask sqlite3
```

3. Set environment variables:
```bash
export BOT_TOKEN="your_bot_token_here"
```

4. Update the `ADMIN_CHAT_ID` in the code with your actual Telegram ID

5. Run the bot:
```bash
python main.py
```

## Usage

### User Commands
- `/start` - Start the bot and see main menu
- `/mybookings` - View your active bookings
- `/about` - Get information about the barbershop
- `/contacts` - Get contact information
- `/stats` - View booking statistics (admin only)

### Booking Process
1. Select "📅 Записаться" from the main menu
2. Choose a service
3. Select a master
4. Pick a date
5. Choose an available time slot
6. Enter your name
7. Provide your phone number
8. Confirm the booking

### Admin Features
- Receive notifications for new bookings
- Access to booking statistics
- Track cancelled appointments

## File Structure
```
├── main.py          # Main bot application
├── bookings.db      # SQLite database (created automatically)
└── README.md        # Documentation
```

## Error Handling

The bot includes comprehensive error handling for:
- Time conflicts (prevents double-bookings)
- Invalid inputs
- Database connection issues
- Network interruptions

## Security Considerations

- Only admin can access statistics
- User data is isolated per account
- Input validation on all user inputs

## Customization

To customize the bot for your business:
1. Modify services in the `init_db()` function
2. Update master information in the `init_db()` function
3. Change business hours by adjusting time ranges in the code
4. Update contact information in the `about()` and `contacts()` functions
5. Modify the admin notification messages as needed

## Troubleshooting

- **Bot not responding**: Check that `BOT_TOKEN` is set correctly
- **Database errors**: Ensure the application has write permissions to create `bookings.db`
- **Admin features not working**: Verify that `ADMIN_CHAT_ID` is set to your correct Telegram ID

## Contributing

Feel free to fork this repository and submit pull requests for improvements.

## License

This project is open source and available under the MIT License.