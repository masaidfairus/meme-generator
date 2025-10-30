# 🎃 Pumpkin's Purrfect Meme Picker

A fun and interactive web application that helps you find the perfect cat meme based on your current emotion!

## Features

- 🐱 Select from various emotions to find matching cat memes
- 🎭 Multiple emotion categories including:
  - Happy
  - Moody
  - Confused
  - Hungry
  - Relaxed
  - Scared
  - Sad
  - Insomniac
  - Dominant
- ✨ Filter options for animated GIFs only
- 🖼️ Random selection from matching cat images
- 💫 Modal display for selected memes
- 🎨 Responsive and user-friendly interface

## Technologies Used

- HTML5
- CSS3
- JavaScript (ES6+)
  - Modules
  - Event Listeners
  - DOM Manipulation
  - Array Methods

## Project Structure

```
meme-generator/
├── index.html
├── index.css
├── index.js
├── data.js
└── images/
    └── (cat meme images and GIFs)
```

## How It Works

1. The application presents a list of emotions to choose from
2. Users can select their current emotion using radio buttons
3. Optional toggle for showing only animated GIFs
4. Clicking "Get Image" displays a random cat meme matching the selected emotion
5. The meme is displayed in a modal that can be closed with the 'X' button

## Styling

- Custom color scheme with warm, cat-friendly colors
- Responsive design for various screen sizes
- Smooth transitions and hover effects
- Karla font family from Google Fonts
- Custom styling for radio buttons and modal display

## Data Structure

The cat memes are stored in `data.js` as an array of objects, each containing:
- Emotion tags
- Image type (GIF/static)
- Image path
- Alt text for accessibility

## Future Enhancements

- Add more cat memes and emotions
- Implement sharing functionality
- Add favorites system
- Include sound effects
- Add dark mode support

---

Developed with 😺 by Masaid Fairus Trimarsongko
