readme_text = """# Task 11: A/B Testing — Hypothesis Testing

## Objective
Perform A/B testing using statistical hypothesis testing to compare two groups
and make a data-driven recommendation.

## Dataset
- cleaned_speakers_data.csv
- Contains user demographic information

## Methodology
- Randomly split data into Control and Test groups
- Metric used: Demographic Age
- Statistical test: Independent Samples T-Test
- Significance level (alpha): 0.05

## Results
- No statistically significant difference observed between control and test groups
- p-value > 0.05

## Conclusion
The tested variation does not show a meaningful impact.
Future experiments should focus on behavioral or conversion-based metrics.
"""

with open("README.md", "w") as f:
f.write(readme_text)
