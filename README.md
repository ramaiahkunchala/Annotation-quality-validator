# Annotation Quality Validator

## 📌 Project Overview

A Python-based validation tool designed to improve data annotation quality by identifying common errors in JSON and CSV annotation files.

This project demonstrates how automated validation can support annotation teams, reduce manual review efforts, and improve dataset consistency.

## 🎯 Objectives

- Identify missing annotation labels and required fields.
- Detect invalid class names and attributes.
- Validate annotation file structures.
- Identify incorrect image references.
- Detect bounding boxes outside image boundaries.
- Generate structured validation reports.

## 🛠️ Technologies Used

- Python
- JSON
- CSV
- Pandas
- Pillow (PIL)

## ⚙️ Key Features

1. JSON and CSV file validation.
2. Missing field detection.
3. Class name verification.
4. Bounding box validation.
5. Duplicate ID detection.
6. Error reporting with severity levels.

## 📂 Project Structure

```text
annotation-quality-validator/
│
├── README.md
├── validator.py
├── requirements.txt
├── sample_data/
│   └── annotations.json
└── reports/
    └── validation_report.csv
```

## 🚀 Future Improvements

- Support additional annotation formats.
- Add an HTML validation dashboard.
- Integrate automated quality metrics.
- Improve validation for image segmentation datasets.

## 👨‍💻 Author

Ramaiah Kunchala

Data Annotation Specialist | AI Data Quality Analyst
