# Risk

## What is Risk?
Risk captures information about the impact on the purpose a product serves
posed by a threat arising from a defect in the product, from an external
source, or from a project constraint. A defect or a constraint is not a risk.

## Potential Threats
* Broken Access Control
  - Only the correct users can act within their role's permissions.
* Cryptographic Failures
  - Any data we have is properly secured and stored.
* Injection
  - Any user inputs are validated, filtered, and sanitized to prevent potential attacks.
*  Insecure Design
  - Ensuring all features are properly implemented and tested to prevent misuse.
* Incorrect Car Emission Data
  - Emission data is properly calculated, to prevent incorrect statistics.

## Risk Analysis
The Risk analysis that follows is based upon the analysis on the following page. [Risk Analysis Worksheet](https://bitbucket.org/odhkrteam/odhkrdesign/wiki/SysInceptionRAWorksheet.md)

*Technical Risk Severity*

| ID| Technical Risk| Bus-Mkt| Bus-Usrs|Bus-Val|
| ------------- |:-------------:|:-----:|:-----:| ----:|
| Tech: R-1| Limited experience using mobile app technologies| - | H | H |
| Tech: R-2    | Team is not experienced using Map technologies. (Android Studio, Flutter, Iconic Framework)      | - | H | H |
| Tech: R-3 | Emission calculations are inaccurate. | M| M | M |
| Tech: R-4 | Any data we have is properly secured and stored.     | M| M | M |
| Tech: R-5 | Inadequate testing does not cover requirements.      | M| M | M |
| Tech: R-6 | Developers have limited time to work due to other classes.     | M| M | M |
| Tech: R-7 | The application is at risk of an injection attack | H | - | - |

*Risk Mitigation PLan*

| ID| Technical Risk| Mitigation|
| ------------- |:-------------:|----:|
| Tech: R-1| Limited experience using mobile app technologies |- |
|Tech: R-2    | Team is not experienced using Map technologies. (Android Studio, Flutter, Iconic Framework) | - |
| Tech: R-3 | Emission calculations are inaccurate. | - |
| Tech: R-4 | Any data we have is properly secured and stored. | - |
| Tech: R-5 | Inadequate testing does not cover requirements. | - |
| Tech: R-6 | Developers have limited time to work due to other classes. | - |
| Tech: R-7 | The application is at risk of an injection attack. | - |

