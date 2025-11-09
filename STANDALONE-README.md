# IRS SEE Exam Prep - Standalone HTML App

## 🎯 What is This?

This is a **simplified, standalone HTML version** of the IRS SEE Exam Prep Workflow that runs directly in your web browser without needing Node.js, npm, or any build tools.

## ✨ Features

- ✅ **Single HTML file** - No installation required
- ✅ **Runs locally** - Just open in your browser
- ✅ **AI-powered** - Uses Google Gemini for scenario generation and evaluation
- ✅ **Progress tracking** - Saves your progress in browser localStorage
- ✅ **All 50 lessons** - Complete IRS SEE exam curriculum
- ✅ **Interactive scenarios** - Real-world tax preparation scenarios
- ✅ **Scoring system** - Get evaluated on your answers (90% to pass)
- ✅ **Easy API setup** - Configure button with connection test

## 🚀 Quick Start

### Step 1: Get a Gemini API Key

1. Go to [Google AI Studio](https://aistudio.google.com/app/apikey)
2. Sign in with your Google account
3. Click "Create API Key"
4. Copy the API key

### Step 2: Open the App

1. Navigate to the folder: `c:\Users\SAQLAINIBRAR\Downloads\IRS SEE Mentor`
2. Double-click on `standalone-app.html`
3. Your default web browser will open the app

### Step 3: Configure Your API Key

- Click the "⚙️ Configure API" button in the top-right corner
- Paste the key you copied in Step 1
- The app will test the connection and show a success message
- The key will be saved in your browser for future use
- You'll see a green "✓ API Connected" badge when ready

### Step 4: Start Learning!

1. Click "Start Today's Lesson" to begin
2. Read the scenario and question
3. Type your answer in the text box
4. Click "Send" or press Ctrl+Enter
5. Review your score and feedback
6. Score 90% or higher to pass and move to the next lesson

## 📋 How It Works

### Lesson Structure

- **50 lessons** covering all IRS SEE exam topics
- **3 parts**: Individuals, Businesses, and Representation
- **Progressive difficulty** - Each lesson builds on previous ones

### Scoring System

- You need **90% or higher** to pass a lesson
- Each lesson includes **2 twist scenarios** to cement your knowledge
- Your progress is automatically saved

### Lesson States

- 🔒 **Locked** - Not yet accessible
- 🔵 **Active** - Currently working on this lesson
- ✅ **Passed** - Completed with 90%+ score

## 💾 Data Storage & Progress

### Where is Progress Saved?

Your progress is saved **locally on your PC** in your browser's **localStorage**:
- **Location**: Stored in your browser's data folder (not in a file)
- **What's saved**: 
  - Lesson completion status (locked/active/passed)
  - Your scores for each lesson
  - Current lesson position
  - Number of twist scenarios completed
  - Your Gemini API key

### Important Notes:

- ✅ **Private**: Data never leaves your computer (except API calls to Gemini)
- ✅ **Persistent**: Survives browser restarts
- ✅ **Per-browser**: Chrome and Firefox have separate storage
- ⚠️ **Browser-specific**: Clearing browser data will reset progress
- ⚠️ **Not synced**: Progress won't sync across devices

## 🔧 Troubleshooting

### "API call failed" Error

**Problem:** Your API key might be invalid or expired.

**Solution:**
1. Click the "⚙️ Configure API" button
2. Enter a new API key
3. The app will test the connection automatically

### Progress Not Saving

**Problem:** Browser localStorage might be disabled.

**Solution:**
- Make sure you're not in Incognito/Private mode
- Check browser settings to allow localStorage
- Try a different browser (Chrome, Firefox, Edge)

### Scenarios Not Generating

**Problem:** API quota exceeded or network issue.

**Solution:**
- Check your internet connection
- Verify API key is valid at [Google AI Studio](https://aistudio.google.com/)
- Wait a few minutes if you've hit rate limits

## 🆚 Differences from Full App

This standalone version is simplified compared to the full React app:

### What's Included:
- ✅ All 50 lessons - Complete curriculum
- ✅ Core lesson functionality
- ✅ AI scenario generation
- ✅ Answer evaluation
- ✅ Progress tracking
- ✅ Twist scenarios
- ✅ Lesson navigation
- ✅ API configuration with testing

### What's Simplified:
- ⚠️ No IRS reference links
- ⚠️ Simplified mock exam
- ⚠️ Basic UI (no advanced components)
- ⚠️ Single-file architecture

### To Use Full App:

If you want all features, use the original React app:

```bash
# Install dependencies
npm install

# Set API key in .env.local
echo GEMINI_API_KEY=your_key_here > .env.local

# Run the app
npm run dev
```

## 📱 Browser Compatibility

Works best in modern browsers:
- ✅ Chrome/Edge (recommended)
- ✅ Firefox
- ✅ Safari
- ⚠️ Internet Explorer (not supported)

## 🔐 Privacy & Security

- Your API key is stored only in your browser
- No data is sent to any server except Google's Gemini API
- All progress is stored locally on your computer
- No tracking or analytics

## 💡 Tips for Best Results

1. **Be specific** - Provide detailed answers with IRS code references
2. **Use proper format** - Include calculations and explanations
3. **Review feedback** - Learn from corrections before retrying
4. **Complete twists** - They help cement your knowledge
5. **Take notes** - Keep a separate notebook for key concepts

## 🆘 Need Help?

### Reset Everything

To start fresh:
1. Open browser console (F12)
2. Type: `localStorage.clear()`
3. Refresh the page

### Change API Key

1. Open browser console (F12)
2. Type: `localStorage.removeItem('GEMINI_API_KEY')`
3. Refresh the page
4. Enter new key when prompted

### Export Progress

To save your progress:
1. Open browser console (F12)
2. Type: `console.log(localStorage.getItem('lessonProgress'))`
3. Copy the output and save to a text file

### Import Progress

To restore saved progress:
1. Open browser console (F12)
2. Type: `localStorage.setItem('lessonProgress', 'PASTE_YOUR_DATA_HERE')`
3. Refresh the page

## 📄 License

This is a simplified version of the IRS SEE Exam Prep Workflow.
For educational purposes only.

## 🙏 Credits

- Built with Google Gemini AI
- Styled with Tailwind CSS
- Based on IRS SEE exam curriculum

---

**Happy Studying! Good luck on your IRS SEE exam! 🎓**
