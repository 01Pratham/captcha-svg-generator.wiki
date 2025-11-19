
1. Store CAPTCHA secret server-side

Never send the text to the client.
Use:

sessions

Redis

signed tokens

2. Increase noise for important flows

Example:

createCaptcha({ noise: 5, length: 6 });

3. Regenerate CAPTCHA on failure

Never reuse CAPTCHAs.

4. Add Rate Limiting

Prevents brute-force attempts across CAPTCHA endpoint.

5. Avoid predictable character sets

Use mixed sets:
A–Z + a–z + numbers

6. HTTPS always

Protects CAPTCHA and sessions from interception.

7. Rotate CAPTCHA every request

Always generate a new one when loading the page.