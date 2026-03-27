# AI-Powered Personalised Fitness and Nutrition Planner

This project is a web-based application that generates personalised fitness and nutrition plans using a large language model. The system is developed using Flask and integrates the OpenRouter API to produce structured 14-day plans based on user-specific inputs such as age, height, weight, fitness goals, dietary preferences, and allergies.

## Features

* User registration and profile management
* Personalised 14-day fitness and nutrition plan generation
* Structured JSON output with validation and error handling
* Nutritional consistency checks (calories and macronutrients)
* Plan revision with version control
* Chat-based interaction for plan refinement
* PDF export of nutrition and workout plans

## Technologies Used

* Python (Flask)
* OpenRouter API (Large Language Model integration)
* SQLite database
* ReportLab (PDF generation)
* HTML/CSS (frontend templates)

## How to Run

1. Clone the repository:

   ```
   git clone https://github.com/amrelbassiounii/ai-fitness-nutrition-planner.git
   ```

2. Navigate to the project folder:

   ```
   cd ai-fitness-nutrition-planner
   ```

3. Install dependencies:

   ```
   pip install -r requirements.txt
   ```

4. Create a `.env` file and add your OpenRouter API key:

   ```
   OPENROUTER_API_KEY=your_api_key_here
   ```

5. Run the application:

   ```
   python app.py
   ```

6. Open your browser and go to:

   ```
   http://127.0.0.1:5000
   ```

## Notes

* The database file is not included in the repository and will be created automatically when the application runs.
* API keys are excluded for security reasons.
* The system includes validation mechanisms to ensure structured and reliable outputs despite the probabilistic nature of large language models.

## Author
Amr Elbassiouni
Final Year Project – BSc Computer Science (AI)
University of the West of England
