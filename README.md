# Gamified Behavioral CAPTCHA using Mouse Dynamics

## Overview
This project implements a gamified behavioral CAPTCHA system designed to differentiate between human users and automated bots using mouse movement dynamics. Unlike traditional CAPTCHA systems that rely on distorted text or image recognition, this approach analyzes user behavior during interaction. The user is asked to drag a loaf of bread emoji into a shopping cart emoji. While performing this task, the system records mouse trajectory data such as movement speed, time taken, and number of stops. These behavioral features are analyzed using a rule-based risk scoring mechanism to classify the user as Human, Suspicious, Likely Bot, or Bot.

## Why Behavioral CAPTCHA?
Traditional image-based and logic-based CAPTCHA systems are increasingly being solved by bots, sometimes even more accurately than humans, due to advances in OCR and machine learning. As automation tools become more sophisticated, static CAPTCHA challenges are becoming less effective. This project explores behavioral biometrics — specifically mouse dynamics — as a more robust alternative. Instead of testing recognition ability, the system evaluates *how* a user interacts with the interface.

Human movement typically contains:
- Natural hesitation
- Variable speed
- Small pauses and micro-adjustments

Bots often generate:
- Extremely fast movements
- Perfectly linear trajectories
- Minimal or no stopping behavior

By analyzing these characteristics, the system attempts to detect automation based on interaction patterns rather than recognition ability.

## System Workflow

1. The user is presented with a graphical interface containing:
   - A shopping cart emoji
   - A loaf of bread emoji
   - A "Check Out" button

2. The user must drag the bread into the shopping cart.

3. During the drag action, the system records:
   - Mouse coordinates
   - Time intervals
   - Movement trajectory

4. Once the user clicks "Check Out":
   - Total time taken is calculated
   - Total distance traveled is computed
   - Average speed is derived
   - Number of stops is counted

5. These features are converted into risk scores using predefined statistical thresholds.

6. A weighted risk score is computed and categorized as:
   - Human
   - Probably Human
   - Suspicious
   - Likely Bot
   - Bot

7. If classified as Human or Probably Human:
   - The user is redirected to a web page.
   
   If classified as Likely Bot or Bot:
   - Redirection is denied.

8. All interaction data is stored in `mouse.csv` for future machine learning model training.

## Risk Scoring Mechanism

The system evaluates three primary behavioral features:

- **Time Taken**
- **Average Mouse Speed**
- **Number of Stops**

Each feature is assigned a risk score based on predefined thresholds derived from behavioral research observations.

The final risk score is computed using weighted aggregation:

Risk = 0.35(Time Risk) + 0.40(Speed Risk) + 0.25(Stops Risk)

Based on the final score, the user is classified into a behavioral category.

## Data Logging and Future Machine Learning Integration

All interaction data is appended to a CSV file (`mouse.csv`), including:

- Time taken
- Average speed
- Number of stops
- Final risk classification

This dataset is intended for future supervised machine learning model development.

Currently, a rule-based system is used due to limited labeled data. A supervised ML model will be implemented once sufficient real-world interaction data is collected.

## Future Expansion

Planned improvements include:

1. **Multi-Object Challenge**
   - Display 5 random grocery items.
   - Provide a list of 3 required items.
   - The user must correctly identify and drag the required items into the cart.
   - This will test both visual recognition and behavioral interaction.

2. **Enhanced Feature Extraction**
   - Maximum trajectory deviation
   - Curvature analysis
   - Acceleration patterns
   - Micro-movement frequency

3. **Bot Simulation**
   - Develop an automated bot to simulate mouse movements.
   - Test whether the system can detect artificial trajectories.
   - Refine thresholds based on experimental results.

4. **Supervised ML Model**
   - Train a classifier using collected interaction data.
   - Replace rule-based scoring with a learned model.
  
## Technologies Used

- Python
- Tkinter (GUI Interface)
- Pandas (Data Logging)
- Math module (Distance Calculations)
- OS module (File Handling)
- Webbrowser module (Redirection)
