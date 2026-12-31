# Shirtificate

CS50P project generating a personalized CS50 shirtificate PDF with fpdf2.

Written for Harvard's CS50 Programming with Python (CS50P). The program prompts for a name and generates an A4 PDF certificate (`shirtificate.pdf`) using the `fpdf2` library: a "CS50 Shirtificate" heading, an image of the CS50 shirt, and the text "<name> took CS50" printed across the shirt in white.

## Usage

```bash
pip install fpdf2
python shirtificate.py
```

Then enter your name when prompted. Note: the program expects a `shirtificate.png` image of the CS50 shirt in the same folder, and it writes the finished certificate to `shirtificate.pdf`.
