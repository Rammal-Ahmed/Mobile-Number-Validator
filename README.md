# Mobile Number Validator
 
A simple Python command-line program that cleans, formats and validates Pakistani mobile numbers.
 
You type a number the way you normally would, with spaces, hyphens, brackets or the `+92` prefix. The program tidies it up, converts it to the local `03XXXXXXXXX` format and tells you whether it is valid. If it is not, it tells you why.
 
I built this as part of my Python practice while learning data analytics, mainly to get comfortable with string handling and `if / elif / else` logic.
 
---
 
## Features
 
- Removes extra spaces, hyphens and brackets from the input
- Converts `+92` and `92` prefixes into the local `0` format
- Checks the number step by step and reports the first problem it finds
- Shows the formatted number and the total digit count
## Validation Rules
 
A number is valid only when it passes all three checks:
 
1. It contains digits only
2. It has exactly 11 digits
3. It starts with `03`
## How to Run
 
You only need Python 3 installed. No extra libraries are required.
 
```bash
git clone https://github.com/Rammal-Ahmed/pakistani-mobile-number-validator.git
cd pakistani-mobile-number-validator
python mobile_number_validator.py
```
 
## Sample Output
 
**Valid number**
 
```
========================================
        MOBILE NUMBER VALIDATOR
========================================
Enter your Mobile Number (+92) (Pak): +92 300-1234567
 
Mobile Number Status : VALID
Formatted Number     : 03001234567
 
Number: 03001234567 | Total Digits = 11 |
 
==================================================
               VALIDATION COMPLETED
         THANK YOU FOR USING THIS PROGRAM
       SEE YOU IN THE NEXT REPOSITORIES..!
==================================================
```
 
**Invalid number**
 
```
Enter your Mobile Number (+92) (Pak): 0211-1234567
 
Mobile Number Status : INVALID
Reason               : Number must start with 03
 
Number: 02111234567 | Total Digits = 11 |
```
 
## Examples
 
| Input               | Result                               |
| ------------------- | ------------------------------------ |
| `03001234567`       | Valid                                |
| `0300-1234567`      | Valid                                |
| `+92 300 1234567`   | Valid, formatted as `03001234567`    |
| `923001234567`      | Valid, formatted as `03001234567`    |
| `0300123456`        | Invalid, only 10 digits              |
| `0211-1234567`      | Invalid, does not start with `03`    |
| `0300-12AB567`      | Invalid, contains letters            |
 
## What I Practiced
 
- Taking user input with `input()`
- String methods: `strip()`, `replace()`, `startswith()`, `isdigit()`
- Conditional logic with `if`, `elif` and `else`
- Formatting console output with `center()` and string repetition
## Possible Improvements
 
- Let the user check several numbers in one run
- Detect the mobile network from the prefix (for example `0300` to `0309`)
- Read numbers from a file and export the results


## About me

# **Rammal Ahmed**

**AI & Data Science Enthusiast** | **Microsoft Dynamics 365 CRM Developer** | **Power Platform** | **UI/UX Designer** | **Graphic Designer & Illustrator**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/rammal-ahmed-58184b325)
[![GitHub](https://img.shields.io/badge/GitHub-Rammal--Ahmed-181717?style=flat&logo=github)](https://github.com/Rammal-Ahmed)

<div align="center">

If you found this useful, consider giving it a star ⭐

**I truly value your feedback and welcome any suggestions for improvement**

**Always open to fresh perspectives, constructive feedback, and new ideas**


## License

This project is licensed under the **MIT License**. See the [LICENSE](LICENSE) file for details

---

*Developed as part of my Python programming practice*

---

**Project Status:** Completed

</div>
