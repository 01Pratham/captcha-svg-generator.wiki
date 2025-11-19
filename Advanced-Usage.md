Custom SVG Manipulation

Since output is raw SVG text, you can modify it:

const captcha = createCaptcha();
let svg = captcha.data.replace("<svg", '<svg class="my-style"');

Using With Frontend (Fetch API)
fetch('/captcha')
  .then(res => res.text())
  .then(svg => {
    document.getElementById('captcha-container').innerHTML = svg;
  });

Using With Sessions

Store the CAPTCHA answer securely:

req.session.captchaText = captcha.text;

Using With Redis (Distributed Apps)
redis.set(`captcha:${sessionId}`, captcha.text, "EX", 120);

Rate Limiting For Security

Combine with express-rate-limit to reduce brute-force:

import rateLimit from "express-rate-limit";

app.use('/captcha', rateLimit({
  windowMs: 60 * 1000,
  max: 20
}));
