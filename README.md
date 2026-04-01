# Real-Time GPS Tracker 🗺️

A real-time location tracking application built with Python, featuring WebSocket real-time updates, map visualization, user authentication, and database integration.

## Features ✨

- **Real-Time Location Tracking**: Track device locations in real-time using WebSocket
- **Map Visualization**: Interactive maps with Folium
- **User Authentication**: JWT-based authentication system
- **Database Integration**: PostgreSQL with SQLAlchemy ORM
- **REST API**: Complete API for location management
- **User Management**: Register, login, and profile management

## Tech Stack 🛠️

- **Backend**: Flask, Flask-SocketIO
- **Database**: PostgreSQL, SQLAlchemy
- **Authentication**: JWT (JSON Web Tokens)
- **Maps**: Folium
- **Caching**: Redis
- **Real-Time**: WebSocket, Socket.IO

## Project Structure 📁

```
real-time-gps-tracker/
├── backend/
│   ├── app/
│   │   ├── __init__.py
│   │   ├── config.py
│   │   ├── extensions.py
│   │   ├── models/
│   │   │   ├── __init__.py
│   │   │   ├── user.py
│   │   │   ├── device.py
│   │   │   └── location.py
│   │   ├── routes/
│   │   │   ├── __init__.py
│   │   │   ├── auth.py
│   │   │   ├── location.py
│   │   │   └── tracking.py
│   │   └── services/
│   │       ├── __init__.py
│   │       └── tracking_service.py
│   └── run.py
├── requirements.txt
├── .env.example
├── .gitignore
└── README.md
```

## Installation 🚀

### Prerequisites
- Python 3.8+
- PostgreSQL 12+
- Redis (optional, for caching)

### Steps

1. **Clone the repository**
```bash
git clone https://github.com/efendynugroho009-droid/real-time-gps-tracker.git
cd real-time-gps-tracker
```

2. **Create virtual environment**
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. **Install dependencies**
```bash
pip install -r requirements.txt
```

4. **Configure environment**
```bash
cp .env.example .env
# Edit .env with your database and configuration
```

5. **Create database**
```bash
createdb gps_tracker_db
```

6. **Run the application**
```bash
python backend/run.py
```

The application will be available at `http://localhost:5000`

## API Endpoints 📡

### Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - User login
- `GET /api/auth/profile` - Get user profile

### Location Tracking
- `POST /api/locations` - Add new location
- `GET /api/locations` - Get location history
- `GET /api/locations/<id>` - Get specific location
- `DELETE /api/locations/<id>` - Delete location

### Devices
- `POST /api/devices` - Register new device
- `GET /api/devices` - Get all devices
- `GET /api/devices/<id>/current` - Get current device location

## WebSocket Events 🔄

- `connect` - Client connects
- `location_update` - New location received
- `device_tracking` - Real-time device tracking
- `disconnect` - Client disconnects

## Contributing 🤝

Contributions are welcome! Please feel free to submit a Pull Request.

## License 📄

This project is licensed under the MIT License.

## Author 👤

**efendynugroho009-droid**

---

Happy tracking! 🚀