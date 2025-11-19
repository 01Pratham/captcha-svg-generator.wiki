# captcha-svg-generator — Overview

captcha-svg-generator is a lightweight, flexible, and fully customizable SVG-based CAPTCHA generator for Node.js applications. It enables developers to add human verification checks without heavy dependencies or image files.

## Key Features
- Generates crisp, scalable SVG captchas.
- Fully customizable: size, noise, fonts, backgrounds, characters.
- Zero external dependencies.
- Works with Express, Koa, Fastify, and any Node.js server.
- Secure random text generation.
- Suited for login forms, APIs, and anti-bot protection.

## Installation
npm install captcha-svg-generator

php
Copy code

## Basic Example
```js
const { createCaptcha } = require('captcha-svg-generator');

const captcha = createCaptcha();
console.log(captcha.data); // SVG markup
console.log(captcha.text); // Text to validate
Explore other wiki pages for advanced usage.