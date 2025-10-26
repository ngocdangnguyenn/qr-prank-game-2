# QR Prank Game - Cybersecurity Education Project

## Overview
Educational project for Vietnamese high school students to raise awareness about online scams and phishing attacks.

## Purpose
- Teach students to recognize online deception techniques
- Develop critical thinking when encountering suspicious websites
- Raise cybersecurity awareness
- Understand psychological manipulation in digital environments

## How It Works
1. **Start**: Scan QR code, enter name to join the "game"
2. **Fake Loading**: Website pretends to load slowly, stuck at 98%
3. **Refresh Loop**: Prompts users to refresh multiple times
4. **The Reveal**: Truth revealed - there was no game!
5. **Leaderboard**: Shows who got pranked the most
6. **Teacher Control**: Teachers can end/reset the game
7. **Real-time**: Instant sync via Firebase

## Educational Value
Demonstrates how:
- Fake websites can appear legitimate
- "Just one more step" psychology tricks users
- Importance of verifying sources before trusting

## Technology
- Pure HTML, CSS, JavaScript
- Firebase Realtime Database
- Responsive design
- No frameworks required

## File Structure
```
qr-prank-game-2/
├── index.html          # Registration page
├── loading.html        # Fake loading page
├── result.html         # Results page
├── leaderboard.html    # Teacher control panel
└── styles.css          # Shared styles
```

## Usage Guide

**For Teachers:**
1. Deploy to GitHub Pages or hosting
2. Generate QR code from URL
3. Open `leaderboard.html` to monitor
4. Enter host password
5. Click "Kết Thúc" to reveal full leaderboard
6. Click "Bắt Đầu Lại" to reset

**For Students:**
1. Scan QR code
2. Enter name
3. Follow instructions
4. Learn about online safety!

## Contact
- **Email**: nndnguyen2016@gmail.com
- **LinkedIn**: [linkedin.com/in/ngocdangnguyenn](https://www.linkedin.com/in/ngocdangnguyenn)