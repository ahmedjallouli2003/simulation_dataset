# Student Data Analysis Dataset

## Overview

This dataset contains comprehensive information about student engagement, academic performance, and demographic characteristics. It captures daily behavioral patterns and academic metrics for students across multiple faculties and departments over a 16-week period (September 2024 - December 2024).

## Dataset Files

### 1. **student_data.csv**
Raw daily engagement metrics and academic performance data for students.
- **Rows:** ~16,000+ records
- **Time Period:** September 1, 2024 - December 21, 2024
- **Granularity:** Daily observations per student

### 2. **student_profiles.csv**
Demographic and academic background information for each student.
- **Rows:** 1,002 unique student records
- **Contains:** Faculty, department, year level, gender, age, and BAC scores

### 3. **student_merged_final (1).csv**
Merged and preprocessed dataset with normalized features and computed engagement indicators.
- **Rows:** 112,002 records
- **Contains:** All original features plus derived engagement metrics and binary indicators

---

## Column Definitions

### **student_data.csv and student_merged_final (1).csv**

#### Identifiers & Time
| Column | Description | Data Type | Example |
|--------|-------------|-----------|---------|
| `student_id` | Unique student identifier | String | S0001, S0002, ... |
| `date` | Date of observation | Date | 2024-09-01 |
| `week` | Academic week number | Integer | 1-16 |

#### Student Demographics (from profiles)
| Column | Description | Data Type | Range |
|--------|-------------|-----------|-------|
| `gender` | Student gender | Binary/Categorical | Male, Female |
| `age` | Student age | Integer | 18-22 |
| `year` | Year of study | Integer | 1-4 |
| `bac_score` | Bachelor admission score | Float | 0-20 |

#### Faculty Information (One-Hot Encoded in merged file)
| Column | Description | Data Type |
|--------|-------------|-----------|
| `faculty_Economics` | Economics faculty indicator | Binary (0/1) |
| `faculty_Engineering` | Engineering faculty indicator | Binary (0/1) |
| `faculty_Law` | Law faculty indicator | Binary (0/1) |
| `faculty_Medicine` | Medicine faculty indicator | Binary (0/1) |
| `faculty_Sciences` | Sciences faculty indicator | Binary (0/1) |

#### Academic Engagement Metrics
| Column | Description | Unit | Notes |
|--------|-------------|------|-------|
| `lms_logins` | Number of LMS platform logins | Count | Daily login frequency |
| `assignment_status` | Assignment submission status | Binary | 1 = submitted, 0 = not submitted |
| `assignment_grade` | Grade received on assignment | Score (0-20) | Only populated on assignment submission days |
| `attendance_rate` | Class attendance indicator | Binary | 1 = present, 0 = absent |
| `library_visit` | Library visit indicator | Binary | 1 = visited, 0 = did not visit |

#### Campus Engagement
| Column | Description | Unit | Notes |
|--------|-------------|------|-------|
| `meals_count` | Number of meals consumed on campus | Count | Daily meal purchases |
| `wifi_active_hours` | Hours connected to campus WiFi | Hours | Daily WiFi connection duration |

#### Derived Features (in student_merged_final only)
| Column | Description | Notes |
|--------|-------------|-------|
| `academic_engagement` | Normalized academic activity score | Combines LMS logins and attendance |
| `social_engagement` | Normalized campus social activity score | Combines meals and library visits |
| `engagement_drop` | Indicator of disengagement trends | Tracks engagement decline |
| `assignment_consistency` | Consistency of assignment submissions | Normalized metric |
| `absenteeism_rate` | Attendance pattern score | Tracks class absence patterns |

---

## Dataset Characteristics

### Student Population
- **Total Unique Students:** 1,002
- **Faculties Represented:** 5 (Economics, Engineering, Law, Medicine, Sciences)
- **Year Levels:** 1-4 (undergraduate programs)
- **Age Range:** 18-22 years
- **Gender Distribution:** Mixed male/female enrollment

### Time Coverage
- **Start Date:** September 1, 2024
- **End Date:** December 21, 2024
- **Duration:** 16 weeks (4 months)
- **Observation Frequency:** Daily

### Data Quality Notes
- **Missing Values:** Some fields contain empty values (represented as blank or NaN)
  - Assignment grades only appear on dates when assignments were submitted
  - Some engagement metrics may be missing for certain students on specific dates
- **Normalization:** Data in `student_merged_final` is normalized to [-1, 1] range
- **Binary Encoding:** Categorical variables are one-hot encoded in merged file
- **Standardization:** Gender and year fields are numerically encoded in merged file

---

## Potential Use Cases

1. **Student Risk Assessment**
   - Early warning systems for at-risk students
   - Predictive modeling of course completion

2. **Engagement Analysis**
   - Campus engagement patterns and trends
   - Correlation between engagement and academic performance
   - Identification of engagement drop-off periods

3. **Academic Performance Prediction**
   - Assignment grade prediction
   - Final course outcome forecasting
   - Impact of attendance on grades

4. **Faculty & Department Comparison**
   - Comparative engagement metrics across departments
   - Faculty-specific engagement patterns

5. **Temporal Patterns**
   - Weekly engagement trends
   - Mid-semester slumps and recovery patterns
   - Impact of time of year on student behavior

6. **Demographic Analysis**
   - Gender differences in engagement
   - Age and year level effects on performance
   - BAC score predictive power

---

## Data Dictionary Summary

### Numerical Columns (Raw Data)
- `lms_logins`: 0-8 logins per day
- `assignment_grade`: 0-20 score scale
- `meals_count`: 0-3 meals per day
- `wifi_active_hours`: 0-12 hours per day
- `age`: 18-22 years
- `bac_score`: 0-20 score scale

### Binary Columns
- `assignment_status`: 0 (not submitted) or 1 (submitted)
- `attended_class`: 0 (absent) or 1 (present)
- `library_visit`: 0 (not visited) or 1 (visited)
- Faculty indicators: 0 or 1

### Categorical Columns
- `student_id`: S0001 to S1002 format
- `date`: YYYY-MM-DD format
- `faculty`: Economics, Engineering, Law, Medicine, Sciences
- `department`: Specific department within faculty
- `gender`: Male, Female
- `year`: 1, 2, 3, or 4

---

## Data Access and Usage

### Recommended Data Processing Workflow

1. **Data Exploration**: Start with `student_profiles.csv` for demographic overview
2. **Raw Analysis**: Use `student_data.csv` for time-series analysis
3. **Predictive Modeling**: Use `student_merged_final (1).csv` with normalized features

### File Sizes
- `student_data.csv`: ~2-3 MB
- `student_profiles.csv`: ~50 KB
- `student_merged_final (1).csv`: ~20-30 MB (normalized and expanded)

### Recommended Tools
- Python: pandas, NumPy, scikit-learn, Matplotlib, Seaborn
- R: tidyverse, caret, ggplot2
- SQL: For large-scale aggregation queries
- Visualization: Tableau, Power BI, or Python libraries

---

## Data Quality Indicators

✓ **High Quality Aspects**
- Consistent date format across records
- Standardized student ID format
- Well-documented categorical values
- Longitudinal design allows trend analysis

⚠️ **Considerations**
- Some fields have missing values (see Data Quality Notes)
- Normalized values in merged file require interpretation
- Large file size may require chunked processing

---

## Citation and References

This dataset represents student engagement and academic performance data collected during Fall 2024 semester. Use this data responsibly and maintain student privacy in any publications or presentations.

---

## Questions and Support

For questions about specific columns, data values, or processing recommendations, refer to the appropriate CSV file structure and the column definitions provided above.

**Last Updated:** March 2026
