API Reference
# API Reference

## createCaptcha(options?)

Generates a new CAPTCHA as an SVG plus the expected text.

### Returns:
{
  data: "<svg>...</svg>",   // The SVG markup for display
  text: "A1B2C3"            // The correct CAPTCHA answer
}

### Options (all optional):

| Option       | Type     | Default        | Description |
|--------------|----------|----------------|-------------|
| width        | number   | 150            | SVG width in pixels |
| height       | number   | 50             | SVG height in pixels |
| length       | number   | 5              | Number of characters |
| noise        | number   | 2              | Noise line count |
| color        | boolean  | true           | Random colored characters |
| background   | string   | "#ffffff"      | SVG background color |
| fontSize     | number   | 40             | Text font size |
| charPreset   | string   | A–Z,0–9        | Allowed character set |

### Example:
```js
const { createCaptcha } = require('captcha-svg-generator');
const captcha = createCaptcha({ length: 6 });

console.log(captcha.data); // SVG
console.log(captcha.text); // Expected value


---
