# Car Dealership Review Platform

A full-stack cloud application for managing car dealerships and customer reviews.

## Project Overview

This project is a comprehensive car dealership review platform that allows users to:
- View dealership information
- Submit and read customer reviews
- User authentication and registration
- Dealership management system

## Technology Stack

- **Backend**: Django REST Framework
- **Database**: 
  - SQLite (Development)
  - IBM Cloudant (Production)
- **Cloud Functions**: 
  - Node.js
  - Python
- **Deployment**: 
  - Docker containerization
  - Kubernetes support

## Project Structure

```
├── cloudant/              # Cloudant database related files
│   └── data/             # Sample data for dealerships and reviews
├── functions/            # Serverless functions
│   ├── get_dealerships/  # Dealership retrieval function
│   ├── get_reviews/      # Reviews retrieval function
│   └── post_review/      # Review submission function
└── server/              # Django backend server
    ├── djangoapp/       # Main application
    ├── static/          # Static assets
    └── templates/       # HTML templates
```

## Setup and Installation

1. Clone the repository
2. Install dependencies:
   ```bash
   cd server
   pip install -r requirements.txt
   ```

3. Set up the database:
   ```bash
   python manage.py migrate
   ```

4. Run the development server:
   ```bash
   python manage.py runserver
   ```

## Docker Deployment

Build the Docker image:
```bash
docker build -t dealership-app ./server
```

Run the container:
```bash
docker run -p 8000:8000 dealership-app
```

## API Endpoints

- `/api/dealerships/`: List all dealerships
- `/api/reviews/`: Get and post reviews
- `/api/auth/`: Authentication endpoints

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Author

Sebastian Rokholt