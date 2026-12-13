# AI Use and Student Success

## Project overview
This beginner-friendly exploratory data analysis project investigates how generative AI use relates to student performance, skill retention, dependency, anxiety, and burnout.

The dataset contains 50,000 student records and 16 original variables. The analysis creates one additional variable, `GPA_Change`, calculated as post-semester GPA minus pre-semester GPA.

## Main question
**How is students' use of generative AI associated with academic outcomes and wellbeing?**

## Supporting questions
1. How many hours per week do students use generative AI?
2. Does GPA change differ across AI-use levels?
3. How do AI hours relate to skill retention and perceived dependency?
4. Which groups show the highest proportion of high burnout risk?
5. Do findings differ by major, year of study, prompt skill, use case, or institutional policy?

## Why this project is powerful
It goes beyond asking whether AI improves grades. It examines the trade-off between performance, retained skills, dependency, and student wellbeing. The project is descriptive and does **not** claim that AI use causes any outcome.

## Repository structure
```text
ai-student-impact-project/
├── data/
│   └── ai_student_impact.csv
├── notebooks/
│   └── ai_student_impact_analysis.ipynb
├── images/
├── .gitignore
├── requirements.txt
└── README.md
```

## Tools
- Python
- pandas
- matplotlib
- seaborn
- Jupyter Notebook

## How to run the project
### Option A: Google Colab, easiest for a beginner
1. Open the notebook file from this repository.
2. Select **Open in Colab** or upload it at https://colab.research.google.com/.
3. Upload `data/ai_student_impact.csv` when needed.
4. Run each cell from top to bottom.

### Option B: Run on your computer
```bash
python -m venv .venv
```

Activate the virtual environment, then run:
```bash
pip install -r requirements.txt
jupyter notebook
```

Open `notebooks/ai_student_impact_analysis.ipynb` and run the cells in order.

## Analysis workflow
1. Understand the business and research questions.
2. Load and inspect the dataset.
3. Check data types, duplicates, and missing values.
4. Create `GPA_Change` and AI-hour bands.
5. Explore distributions and group comparisons.
6. Visualise key relationships.
7. Write careful, non-causal conclusions.

## Early observations to verify in the notebook
- The dataset has 50,000 rows and no missing values in the original columns.
- Average GPA change is approximately +0.203.
- The 20+ weekly AI-hours group has a lower average skill-retention score and a higher share of high burnout risk than the lower-use bands.
- Traditional study hours have a stronger positive correlation with GPA change than weekly AI hours in this dataset.

These are descriptive patterns, not proof of cause and effect.

## Suggested final portfolio conclusion
The analysis suggests that moderate generative-AI use may coexist with positive student outcomes, while very high use is associated with greater dependency, lower skill retention, and higher burnout risk. Traditional study remains strongly associated with GPA improvement. Institutions may therefore benefit from teaching balanced AI use, prompt literacy, citation practices, and independent learning habits.

## Limitations
- Observational data cannot establish causation.
- Self-reported measures may contain bias.
- Other factors may influence both AI use and academic outcomes.
- Group averages can hide individual differences.

## Future improvements
- Build a Streamlit dashboard.
- Add a simple burnout-risk classification model.
- Compare model performance and fairness across student groups.
- Add confidence intervals and statistical tests.

## Author
Pfariso Marvelous Nedzamba
www.linkedin.com/in/pfariso-marvelous-nedzamba-21ba10215
