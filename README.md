# Insighta Web Portal

A secure profile management system built with HTML, CSS, and JavaScript, featuring GitHub OAuth authentication.

## Features

- **GitHub OAuth Login**: Secure authentication using GitHub OAuth.
- **Profile Management**: View and manage user profiles after authentication.
- **Responsive Design**: Clean, modern UI with responsive layout.

## Prerequisites

- A Python backend server running on `http://127.0.0.1:5500` (port 5500, not 5000 as mentioned in error messages).
- GitHub OAuth application configured with the correct redirect URIs.

## Installation and Setup

1. **Clone the repository**:
   ```bash
   git clone https://github.com/Switest/insighta-web.git
   cd insighta-web
   ```

2. **Start the Python backend**:
   - Ensure your Python backend is running and listening on port 5500.
   - The backend should provide endpoints like `/api/v1/auth/github` and `/api/v1/profiles`.

3. **Open the web portal**:
   - Open `index.html` in your web browser.
   - Click "Login with GitHub" to authenticate.
   - After login, click "View Profiles" to fetch and display profiles.

## API Endpoints

- `GET /api/v1/auth/github`: Initiates GitHub OAuth login.
- `GET /api/v1/profiles`: Retrieves user profiles (requires Bearer token).

## Technologies Used

- HTML5
- CSS3
- JavaScript (ES6+)
- Fetch API for HTTP requests

## Contributing

1. Fork the repository.
2. Create a feature branch.
3. Make your changes.
4. Submit a pull request.

## License

This project is licensed under the MIT License.

## Repository

[GitHub Repository](https://github.com/Switest/insighta-web)