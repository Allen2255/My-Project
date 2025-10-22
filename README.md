# Allen George Music Streaming App

A modern, responsive music streaming application built with HTML, CSS, and JavaScript. This project simulates a Spotify-like interface with user authentication, music library management, and social features.

## 🎵 Features

- **User Authentication**: Secure login system with username/password
- **Music Library**: Browse playlists, artists, and albums
- **Social Features**: Add friends and share music
- **AI Recommendations**: Personalized music suggestions
- **Feedback System**: User feedback collection
- **Responsive Design**: Works on desktop and mobile devices
- **Modern UI**: Dark theme with smooth animations

## 📁 Project Structure

```
├── index.html                          # Main homepage
├── test.html                           # Login page
├── addfriends.html                     # Add friends page
├── Searchpage.html                     # Music recommendations
├── ai music recomendation page.html    # AI suggestions
├── feedback form.html                  # User feedback
├── style.css                           # Main stylesheet
├── client.c                            # C network client (bonus)
├── *.jpg                               # Image assets (albums, artists, etc.)
└── README.md                           # This file
```

## 🚀 Quick Start

### Prerequisites

- A modern web browser (Chrome, Firefox, Safari, Edge)
- Python 3.x (for local server) - *Optional but recommended*

### Method 1: Direct File Opening (Simplest)

1. **Download/Clone** this project to your computer
2. **Double-click** on `index.html` to open it in your default browser
3. **Navigate** to the login page and use the credentials below

### Method 2: Local Server (Recommended)

1. **Open Terminal/Command Prompt** in the project directory
2. **Start the server**:
   ```bash
   python -m http.server 8000
   ```
3. **Open your browser** and go to: `http://localhost:8000`
4. **Login** with the credentials provided below

## 🔐 Login Credentials

- **Username**: `user`
- **Password**: `2255`

## 📱 How to Use

1. **Login**: Use the credentials above to access the app
2. **Browse Music**: Explore your library, playlists, and recommendations
3. **Add Friends**: Connect with other users through the "Add Friends" page
4. **Get Recommendations**: Discover new music through AI suggestions
5. **Provide Feedback**: Share your thoughts through the feedback form

## 🎨 Pages Overview

- **Homepage** (`index.html`): Main dashboard with music library and quick access
- **Login** (`test.html`): User authentication page
- **Add Friends** (`addfriends.html`): Social features to connect with friends
- **Recommendations** (`Searchpage.html`): Music discovery and recommendations
- **AI Suggestions** (`ai music recomendation page.html`): AI-powered music suggestions
- **Feedback** (`feedback form.html`): User feedback collection system

## 🛠️ Technical Details

### Frontend Technologies
- **HTML5**: Semantic markup and structure
- **CSS3**: Modern styling with flexbox and responsive design
- **JavaScript**: Client-side functionality and localStorage for session management

### Features Implementation
- **Authentication**: Client-side validation with hardcoded credentials
- **Session Management**: Uses localStorage to maintain login state
- **Responsive Design**: Mobile-first approach with flexible layouts
- **Interactive Elements**: Clickable library items and navigation

## 🔧 Development

### Running the C Client (Bonus)

The project includes a C network client (`client.c`) for demonstration purposes:

1. **Install GCC/MinGW-w64** on Windows
2. **Compile the client**:
   ```bash
   gcc -o client client.c
   ```
3. **Run the client**:
   ```bash
   ./client
   ```

*Note: This requires a corresponding server to be running on port 43454*

### Customization

- **Styling**: Modify `style.css` to change colors, fonts, and layout
- **Content**: Update HTML files to change text, images, and structure
- **Functionality**: Edit JavaScript sections to add new features

## 📸 Screenshots

The application features:
- Dark theme with purple accents
- Album artwork displays
- Music player controls
- Library organization
- Social features interface

## 🤝 Contributing

This is a demo project, but feel free to:
- Add new features
- Improve the UI/UX
- Fix bugs
- Add more interactive elements

## 📝 License

This project is for educational and demonstration purposes.

## 🐛 Troubleshooting

### Common Issues

1. **Images not loading**: Ensure all `.jpg` files are in the same directory
2. **Login not working**: Double-check username (`user`) and password (`2255`)
3. **Server won't start**: Make sure Python is installed and port 8000 is available
4. **C client won't compile**: Install GCC/MinGW-w64 or use Visual Studio

### Browser Compatibility

- Chrome 60+
- Firefox 55+
- Safari 12+
- Edge 79+

## 📞 Support

For questions or issues, please check:
1. This README file
2. Browser console for JavaScript errors
3. Ensure all files are in the correct directory structure

---

**Enjoy your music! 🎵**
