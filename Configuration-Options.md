
## **3. Configuration Options**
Configuration Options
The createCaptcha(options) function accepts multiple configuration fields for customizing CAPTCHA output.

Available Options
Option	Type	Default	Description
width	number	150	Width of SVG
height	number	50	Height of SVG
length	number	5	Number of characters
noise	number	2	Noise lines
fontSize	number	40	Text size
color	boolean	true	Random colored text
background	string	"#ffffff"	Background color
charPreset	string	A–Z,0–9	Allowed characters

Examples
High Noise
js
Copy code
createCaptcha({ length: 6, noise: 5 });
Custom Characters
js
Copy code
createCaptcha({ charPreset: 'abcdef123456' });
yaml
Copy code
