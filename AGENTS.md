# AGENTS.md

A full-stack web application with HTML/CSS/JavaScript frontend and Python backend.

## Project Overview

This is a full-stack web development project consisting of:
- **Frontend**: HTML, CSS, and vanilla JavaScript for client-side functionality
- **Backend**: Python with Flask/FastAPI for server-side logic and API endpoints
- **Architecture**: Traditional client-server architecture with REST API communication

## Project Structure

```
/
├── frontend/              # Client-side code
│   ├── index.html        # Main HTML entry point
│   ├── css/              # Stylesheets
│   │   ├── main.css      # Main stylesheet
│   │   ├── components/   # Component-specific styles
│   │   └── utilities/    # Utility classes and resets
│   ├── js/               # JavaScript files
│   │   ├── main.js       # Main application logic
│   │   ├── api/          # API communication modules
│   │   ├── components/   # UI component scripts
│   │   └── utils/        # Utility functions
│   └── assets/           # Static assets (images, fonts, etc.)
├── backend/              # Server-side code
│   ├── app.py           # Main application entry point
│   ├── requirements.txt  # Python dependencies
│   ├── api/             # API route handlers
│   ├── models/          # Data models and database schemas
│   ├── services/        # Business logic layer
│   ├── utils/           # Utility functions
│   └── config/          # Configuration files
├── docs/                # Documentation
├── tests/               # Test files
│   ├── frontend/        # Frontend tests
│   └── backend/         # Backend tests
└── AGENTS.md           # This file
```

## Setup Instructions

### Prerequisites
- Python 3.8+ installed
- Modern web browser for frontend development
- Text editor or IDE with support for HTML, CSS, JS, and Python

### Initial Setup
```bash
# Backend setup
cd backend
python -m venv venv
# Windows
venv\Scripts\activate
# macOS/Linux
source venv/bin/activate

pip install -r requirements.txt

# Start backend server
python app.py
```

### Frontend Setup
```bash
# Frontend is served directly via browser or simple HTTP server
cd frontend
# Option 1: Direct file opening
# Open index.html in your browser

# Option 2: Simple HTTP server (recommended for development)
python -m http.server 8080
# Or if you have Node.js installed:
npx serve .
```

## Development Workflow

### Frontend Development
- **HTML**: Use semantic HTML5 elements, maintain proper document structure
- **CSS**: Follow BEM methodology for class naming, use CSS custom properties for theming
- **JavaScript**: Use ES6+ features, maintain modular code structure, avoid global variables

### Backend Development
- **Python**: Follow PEP 8 style guidelines, use type hints where appropriate
- **API Design**: RESTful endpoints, consistent JSON responses, proper HTTP status codes
- **Database**: Use SQLAlchemy ORM for database operations (if applicable)

## Code Style Guidelines

### HTML
- Use semantic HTML5 elements (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>`)
- Indent with 2 spaces
- Use lowercase for element names and attributes
- Include proper meta tags and accessibility attributes

### CSS
- Follow BEM (Block Element Modifier) methodology
- Use CSS custom properties for colors, spacing, and typography
- Mobile-first responsive design approach
- Indent with 2 spaces
- Group related properties together

### JavaScript
- Use ES6+ features (const/let, arrow functions, template literals, modules)
- Follow functional programming patterns where possible
- Use camelCase for variable and function names
- Indent with 2 spaces
- Use single quotes for strings

### Python
- Follow PEP 8 style guide
- Use type hints for function parameters and return values
- Use snake_case for variable and function names
- Use PascalCase for class names
- Indent with 4 spaces
- Maximum line length of 88 characters (Black formatter standard)

## Dependencies and Package Management

### Frontend Dependencies
- **No build tools required** - Uses vanilla HTML, CSS, and JavaScript
- External libraries loaded via CDN links in HTML files
- Common libraries to consider:
  - CSS frameworks: Bootstrap, Tailwind CSS
  - JS utilities: Axios for HTTP requests, Day.js for date handling

### Backend Dependencies
- **Package manager**: pip with requirements.txt
- **Core dependencies**:
  - Flask or FastAPI for web framework
  - python-dotenv for environment variables
  - requests for external API calls
- **Development dependencies**:
  - pytest for testing
  - black for code formatting
  - flake8 for linting
  - mypy for type checking

## Testing Instructions

### Frontend Testing
```bash
# Manual testing in browser
cd frontend
python -m http.server 8080
# Open http://localhost:8080 in browser

# If using automated testing tools
npm install -g jest
# Run tests (if configured)
npm test
```

### Backend Testing
```bash
cd backend
# Activate virtual environment first
source venv/bin/activate  # or venv\Scripts\activate on Windows

# Run tests
pytest tests/

# Run with coverage
pytest --cov=. tests/

# Run specific test file
pytest tests/test_api.py
```

## Build and Deployment

### Frontend
- **Development**: Serve directly from file system or simple HTTP server
- **Production**: 
  - Minify CSS and JavaScript files
  - Optimize images and assets
  - Deploy to static hosting (Netlify, Vercel, GitHub Pages)

### Backend
- **Development**: Run directly with `python app.py`
- **Production**:
  - Use WSGI server like Gunicorn
  - Set environment variables for production settings
  - Deploy to cloud platforms (Heroku, AWS, DigitalOcean)

## API Endpoints

Document your API endpoints here as you build them:

```
GET /api/health          - Health check endpoint
GET /api/data           - Retrieve data
POST /api/data          - Create new data
PUT /api/data/:id       - Update existing data
DELETE /api/data/:id    - Delete data
```

## Environment Variables

### Backend (.env file)
```
FLASK_ENV=development
DATABASE_URL=sqlite:///app.db
SECRET_KEY=your-secret-key
API_BASE_URL=http://localhost:5000
```

### Frontend
- API endpoints configured in `js/config.js`
- No sensitive data should be exposed in frontend code

## Common Development Tasks

### Adding New Features
1. **Frontend**: Create HTML structure, add CSS styles, implement JS functionality
2. **Backend**: Define API endpoints, implement business logic, add tests
3. **Integration**: Connect frontend to backend via API calls

### Debugging
- **Frontend**: Use browser developer tools, console.log for debugging
- **Backend**: Use Python debugger (pdb), logging for troubleshooting
- **Network**: Monitor API calls in browser Network tab

### Performance Optimization
- **Frontend**: Minimize HTTP requests, optimize images, lazy load content
- **Backend**: Database query optimization, caching, async operations where appropriate

## Security Considerations

- **Frontend**: Validate user inputs, sanitize data before display, use HTTPS
- **Backend**: Input validation, SQL injection prevention, proper authentication/authorization
- **API**: Rate limiting, CORS configuration, secure headers

## Deployment Checklist

### Pre-deployment
- [ ] All tests passing
- [ ] Code formatted and linted
- [ ] Environment variables configured
- [ ] Database migrations applied (if applicable)
- [ ] Security configurations reviewed

### Frontend Deployment
- [ ] Assets optimized and minified
- [ ] API endpoints updated for production
- [ ] Error handling implemented
- [ ] SEO meta tags added

### Backend Deployment
- [ ] Production dependencies installed
- [ ] Database configured
- [ ] Environment variables set
- [ ] Health check endpoint working
- [ ] Logging configured

## Troubleshooting

### Common Issues
- **CORS errors**: Configure backend to allow frontend domain
- **Module not found**: Check Python virtual environment activation
- **404 errors**: Verify API endpoint URLs and routing
- **Database connection**: Check database URL and credentials

### Getting Help
- Check console errors in browser developer tools
- Review backend logs for error messages
- Verify API endpoints with tools like Postman or curl
- Check network connectivity between frontend and backend

## Agent-Specific Instructions

When working on this project:
1. **Always activate the Python virtual environment** before running backend commands
2. **Test API endpoints** after making backend changes
3. **Refresh browser** after making frontend changes
4. **Follow the established file structure** when creating new files
5. **Update this AGENTS.md file** when adding new dependencies or changing project structure
6. **Run tests** before committing changes
7. **Check both frontend and backend** when implementing new features