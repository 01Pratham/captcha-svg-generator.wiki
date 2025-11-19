This guide covers installation, generating your first CAPTCHA, and integrating the library in real applications.

1. Installation
npm install captcha-svg-generator

2. Generate a Simple CAPTCHA
const { createCaptcha } = require('captcha-svg-generator');

const captcha = createCaptcha({
  width: 200,
  height: 70,
  length: 6,
  noise: 3,
});

console.log(captcha.data);
console.log(captcha.text);

3. Use with Express
const express = require('express');
const session = require('express-session');
const { createCaptcha } = require('captcha-svg-generator');

const app = express();
app.use(session({ secret: 'secret', resave: false, saveUninitialized: true }));

app.get('/captcha', (req, res) => {
  const captcha = createCaptcha();
  req.session.captcha = captcha.text;

  res.type('svg');
  res.send(captcha.data);
});

app.post('/verify', express.urlencoded({ extended: true }), (req, res) => {
  const input = req.body.captcha;

  if (input === req.session.captcha) {
    res.send("Valid captcha");
  } else {
    res.send("Invalid captcha");
  }
});

app.listen(3000);