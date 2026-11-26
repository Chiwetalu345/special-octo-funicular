# Frontend Mentor - NFT Preview Card Component Solution

This is my solution to the [NFT Preview Card Component Challenge](https://www.frontendmentor.io/challenges/nft-preview-card-component-SbdUL_w0U) on Frontend Mentor. This challenge focuses on building a responsive card component with interactive hover states while accurately matching the provided design.

## Table of Contents

- [Frontend Mentor - NFT Preview Card Component Solution](#frontend-mentor---nft-preview-card-component-solution)
  - [Table of Contents](#table-of-contents)
  - [Overview](#overview)
    - [The Challenge](#the-challenge)
    - [Screenshot](#screenshot)
    - [Links](#links)
  - [My Process](#my-process)
    - [Built With](#built-with)
    - [What I Learned](#what-i-learned)
    - [Continued Development](#continued-development)
  - [Author](#author)
  - [Acknowledgments](#acknowledgments)

## Overview

### The Challenge

Users should be able to:

- View the optimal layout depending on their device's screen size
- See hover states for all interactive elements
- Interact with the NFT image overlay effect
- Identify important information such as the NFT price, remaining time, and creator details

### Screenshot

![alt text](image-1.png)

### Links

- Solution URL: Add your Frontend Mentor solution URL here
- Live Site URL: Add your deployed project URL here

## My Process

### Built With

- Semantic HTML5
- CSS3
- CSS Reset
- Flexbox
- Responsive Design Principles
- Google Fonts (Outfit)
- Mobile-first workflow
- CSS Transitions and Hover Effects

### What I Learned

This project helped me strengthen my understanding of positioning elements and creating hover interactions.

One of the most valuable concepts I practiced was creating an image overlay using absolute positioning and opacity transitions:

```css
.overlay {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-color: hsla(178, 100%, 50%, 0.5);
  opacity: 0;
  transition: opacity 0.5s ease;
}

.container:hover .overlay {
  opacity: 1;
}
```

I also gained more experience using Flexbox to align content and create clean layouts:

```css
.price-info {
  display: flex;
  justify-content: space-between;
  align-items: center;
}
```

Additionally, I practiced implementing smooth hover states on headings and links to improve the user experience.

### Continued Development

In future projects, I would like to continue improving:

- Accessibility practices, including meaningful alt text and keyboard navigation
- Advanced CSS animations and transitions
- Responsive design techniques for larger and more complex layouts
- Writing cleaner and more reusable CSS using custom properties and methodologies such as BEM

## Author

- Frontend Mentor - [@yourusername]
- GitHub - [Your GitHub Profile](https://github.com/Chiwetalu345/)

## Acknowledgments

Thanks to Frontend Mentor for providing realistic front-end challenges that help developers improve their HTML and CSS skills through practical projects.