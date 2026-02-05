# MathQuest - Quick Start Guide 🚀

A complete elementary math learning application with question generation, progress tracking, and adaptive learning.

## 📦 What's Included

1. **Database Schema** (`math_app_schema.sql`)
   - Complete relational database design
   - User management, progress tracking, sessions
   - Ready for PostgreSQL or SQLite

2. **Question Generator** (`question_generator.py`)
   - Algorithmic generation for all math operations
   - Adaptive difficulty levels
   - Word problems, fractions, comparisons
   - Smart wrong-answer generation

3. **REST API** (`api_server.py`)
   - Flask-based backend
   - User management endpoints
   - Question generation API
   - Session and progress tracking
   - Leaderboard system

4. **Web Prototype** (`mathquest_prototype.html`)
   - Single-file React application
   - Complete working demo
   - No build process needed
   - Responsive design

5. **Documentation** (`DOCUMENTATION.md`)
   - Complete implementation guide
   - API documentation
   - Scaling strategies
   - Future enhancements

## ⚡ Quick Start (3 Minutes)

### Option 1: Try the Prototype (Fastest)

1. Open `mathquest_prototype.html` in your browser
2. Configure your practice session
3. Start practicing!

**No installation required!** The prototype runs entirely in your browser.

### Option 2: Run Full Backend + Frontend

```bash
# 1. Install Python dependencies
pip install -r requirements.txt

# 2. Start the API server
python api_server.py

# API runs on http://localhost:5000

# 3. In another terminal, test the API
curl http://localhost:5000/api/health
```

## 🎯 Testing the System

### Test the Question Generator

```bash
python question_generator.py
```

This will generate sample questions for all types and difficulty levels.

### Test the API

```bash
# Health check
curl http://localhost:5000/api/health

# Create a user
curl -X POST http://localhost:5000/api/users \
  -H "Content-Type: application/json" \
  -d '{"username": "john", "email": "john@example.com", "grade": 3}'

# Generate a question
curl -X POST http://localhost:5000/api/questions/generate \
  -H "Content-Type: application/json" \
  -d '{"type": "addition", "difficulty": 2, "grade": 2}'

# Get topics
curl http://localhost:5000/api/topics

# Get leaderboard
curl http://localhost:5000/api/leaderboard
```

## 📚 Project Structure

```
mathquest/
├── math_app_schema.sql          # Database schema
├── question_generator.py        # Question generation algorithms
├── api_server.py                # REST API backend
├── mathquest_prototype.html     # Working web prototype
├── DOCUMENTATION.md             # Complete documentation
├── requirements.txt             # Python dependencies
└── README.md                    # This file
```

## 🔧 Configuration

### Database Setup

**SQLite (Default - No Setup Needed)**
The API automatically creates and initializes an SQLite database.

**PostgreSQL (Production)**
```bash
# 1. Create database
createdb mathquest

# 2. Run schema
psql mathquest < math_app_schema.sql

# 3. Update api_server.py connection string
DATABASE = 'postgresql://user:pass@localhost/mathquest'
```

### Environment Variables

Create a `.env` file:
```env
FLASK_ENV=development
DATABASE_URL=sqlite:///mathquest.db
SECRET_KEY=your-secret-key-here
JWT_SECRET_KEY=your-jwt-secret
```

## 🎨 Customization

### Adding New Question Types

Edit `question_generator.py`:

```python
def generate_custom_question(self, difficulty: int, grade: int) -> Question:
    """Your custom question logic here"""
    
    # Generate question
    question_text = "Your question..."
    correct_answer = "42"
    choices = ["42", "43", "41", "44"]
    
    return Question(
        question_text=question_text,
        correct_answer=correct_answer,
        choices=choices,
        question_type="custom",
        difficulty=difficulty
    )
```

### Customizing the UI

The prototype (`mathquest_prototype.html`) uses inline styles. To customize:

1. Change colors in the `<style>` section
2. Modify component logic in the React code
3. Add new features in the `MathQuestApp` component

### Adding New API Endpoints

In `api_server.py`:

```python
@app.route('/api/custom-endpoint', methods=['POST'])
def custom_endpoint():
    data = request.json
    
    # Your logic here
    
    return jsonify({
        'success': True,
        'data': result
    })
```

## 📊 Key Features Demonstrated

### Question Generation
- ✅ Addition, Subtraction, Multiplication, Division
- ✅ Word Problems
- ✅ Fractions
- ✅ Number Comparisons
- ✅ Place Value
- ✅ Adaptive difficulty
- ✅ Smart wrong-answer generation

### Progress Tracking
- ✅ User statistics
- ✅ Topic mastery levels
- ✅ Session history
- ✅ Streak tracking
- ✅ Points system

### API Features
- ✅ RESTful design
- ✅ JSON responses
- ✅ Error handling
- ✅ Database integration
- ✅ Session management

### UI Features
- ✅ Responsive design
- ✅ Real-time feedback
- ✅ Progress visualization
- ✅ Gamification elements
- ✅ Results analytics

## 🚀 Deployment Options

### 1. Simple Hosting (Static Prototype)
Upload `mathquest_prototype.html` to:
- GitHub Pages
- Netlify
- Vercel
- Any web server

### 2. Full Stack Deployment

**Backend (Heroku)**
```bash
# Add Procfile
echo "web: python api_server.py" > Procfile

# Deploy
heroku create mathquest-api
git push heroku main
```

**Backend (AWS/DigitalOcean)**
```bash
# Use Docker
docker build -t mathquest-api .
docker run -p 5000:5000 mathquest-api
```

**Frontend (Separate)**
- Build React app: `npm run build`
- Deploy to Netlify/Vercel
- Point API calls to your backend URL

### 3. All-in-One (Single Server)
- Deploy API with Flask
- Serve prototype as static file
- Use nginx as reverse proxy

## 🧪 Testing

### Manual Testing Checklist

- [ ] Generate 10 questions of each type
- [ ] Verify all answer choices are valid
- [ ] Check difficulty progression works
- [ ] Test session creation and submission
- [ ] Verify progress updates correctly
- [ ] Test leaderboard ranking
- [ ] Check edge cases (invalid inputs)

### Automated Testing

```bash
# Install pytest
pip install pytest pytest-flask

# Run tests
pytest test_api.py
```

## 📈 Performance Tips

1. **Cache Common Questions**
   ```python
   from functools import lru_cache
   
   @lru_cache(maxsize=100)
   def cached_question_generation(...):
       pass
   ```

2. **Database Indexing**
   - Already included in schema
   - Add more indexes for specific queries

3. **API Rate Limiting**
   ```python
   from flask_limiter import Limiter
   
   limiter = Limiter(app, default_limits=["100 per hour"])
   ```

## 🐛 Troubleshooting

### "Module not found" error
```bash
pip install -r requirements.txt
```

### Database connection error
```bash
# Verify database exists
ls mathquest.db

# Or reinitialize
rm mathquest.db
python api_server.py
```

### CORS errors in browser
- Ensure Flask-CORS is installed
- Check API is running on correct port
- Verify frontend is making requests to correct URL

### Questions not generating
```bash
# Test generator directly
python question_generator.py

# Check for errors in output
```

## 📖 Next Steps

1. **Read the Documentation**
   - Open `DOCUMENTATION.md` for detailed guides
   - Understand the database schema
   - Learn about scaling strategies

2. **Customize for Your Needs**
   - Add your curriculum standards
   - Create custom question types
   - Design your own UI theme

3. **Add Features**
   - Teacher dashboard
   - Parent reports
   - Mobile app
   - AI recommendations

4. **Deploy to Production**
   - Choose hosting provider
   - Set up SSL/HTTPS
   - Configure environment variables
   - Add authentication

## 🤝 Contributing

Contributions welcome! Please:
1. Fork the repository
2. Create a feature branch
3. Add tests for new features
4. Update documentation
5. Submit a pull request

## 📞 Getting Help

- Read `DOCUMENTATION.md` for detailed information
- Check the code comments for inline documentation
- Review the example API calls above
- Test with the provided prototype first

## 📄 License

MIT License - Free to use for educational or commercial purposes!

## 🎓 Educational Use

Perfect for:
- School projects
- Learning platform development
- EdTech startups
- Coding bootcamp projects
- Portfolio demonstrations

---

**Built with ❤️ for education**

Start with the prototype, explore the API, and build something amazing! 🚀
# MathApp
