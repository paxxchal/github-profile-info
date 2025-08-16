# 🐙 GitHub Profile Finder

A beautiful, responsive web application that allows you to search for any GitHub user and view their profile information in an elegant card layout.

## ✨ Features

- **🔍 User Search**: Search for any GitHub user by their username
- **📱 Responsive Design**: Works perfectly on desktop, tablet, and mobile devices
- **🎨 Modern UI**: Beautiful gradient design with smooth animations
- **📊 Profile Statistics**: View public repos, gists, followers, and following counts
- **🔗 Quick Links**: Direct links to GitHub profile and blog (if available)
- **⚡ Real-time API**: Uses GitHub's official API for accurate, up-to-date information
- **🚫 Input Validation**: Built-in username validation with helpful error messages
- **📱 Mobile Optimized**: Touch-friendly interface for mobile users

## 🚀 How to Use

1. **Open the Application**: Simply open `github-profile-finder.html` in any modern web browser
2. **Enter Username**: Type a GitHub username in the search field (e.g., `kamranahmedse`)
3. **Search**: Click the "Search Profile" button or press Enter
4. **View Results**: The user's profile information will be displayed in a beautiful card format

## 🛠️ Technical Details

- **Frontend**: Pure HTML, CSS, and JavaScript (no frameworks required)
- **API**: GitHub REST API v3
- **Styling**: Modern CSS with gradients, shadows, and animations
- **Responsiveness**: CSS Grid and Flexbox for responsive layouts
- **Browser Support**: Works in all modern browsers

## 📱 What Information is Displayed

- **Profile Picture**: User's GitHub avatar
- **Basic Info**: Full name, username, bio, location, company
- **Social Links**: Blog and Twitter (if available)
- **Account Details**: Join date
- **Statistics**: 
  - Public repositories
  - Public gists
  - Followers count
  - Following count
- **Quick Actions**: Links to GitHub profile and personal blog

## 🔧 API Rate Limits

The application uses GitHub's public API, which has rate limits:
- **Unauthenticated requests**: 60 requests per hour
- **Authenticated requests**: 5,000 requests per hour

If you hit the rate limit, you'll see a helpful error message.

## 📁 Project Structure

```
github-profile-info/
├── README.md                    # This file
└── github-profile-finder.html  # Main application file
```

## 🌟 Features in Detail

### Search Functionality
- Real-time username validation
- Support for letters, numbers, and hyphens
- Maximum length validation (39 characters)
- Clear error messages for invalid inputs

### User Interface
- Gradient backgrounds and modern card design
- Smooth hover effects and transitions
- Loading spinner during API calls
- Responsive grid layouts
- Mobile-first design approach

### Error Handling
- User not found scenarios
- API rate limit exceeded
- Network errors
- Invalid username formats

## 🚀 Getting Started

1. **Clone or Download**: Get the project files
2. **Open in Browser**: Double-click `github-profile-finder.html` or drag it into your browser
3. **Start Searching**: Enter any GitHub username and explore profiles!

## 🎯 Use Cases

- **Developers**: Quickly check colleague or contributor profiles
- **Recruiters**: Research potential candidates' GitHub activity
- **Students**: Learn from open source contributors
- **Anyone**: Discover interesting developers and their work

## 🤝 Contributing

This is a simple, single-file application, but if you'd like to contribute:
1. Fork the repository
2. Make your improvements
3. Submit a pull request

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 🙏 Acknowledgments

- Built with GitHub's public API
- Inspired by the need for a simple, beautiful GitHub profile viewer
- Uses modern web standards for the best user experience

---

**Happy GitHub Profile Hunting! 🎉**
