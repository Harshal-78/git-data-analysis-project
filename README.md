
# Sales Data Analysis Project

## 1. Project Overview

This project demonstrates a basic sales data analysis workflow using Git and GitHub.

It contains a sample sales dataset and analysis notes to understand sales performance, product performance, and regional performance.

## 2. Project Objectives

- Analyze total sales and profit.
- Identify the highest-performing region.
- Compare product categories.
- Understand sales performance.
- Practise Git branching, merging, and conflict resolution.

## 3. Project Structure

```text
git-data-analysis-project/
|-- .gitignore
|-- README.md
|-- data/
|   |-- sales.csv
|-- notes/
    |-- analysis-notes.md
```

## 4. Dataset Information

The dataset contains 10 sales records and 9 columns.

| Column | Description |
|---|---|
| OrderID | Unique order identifier |
| OrderDate | Date of the order |
| Region | Sales region |
| Category | Product category |
| Product | Product name |
| Quantity | Units sold |
| UnitPrice | Price per unit |
| Sales | Total sales amount |
| Profit | Profit earned |

## 5. Setup Instructions

1. Clone the repository:

   `git clone https://github.com/Harshal-78/git-data-analysis-project.git`

2. Open the project folder:

   `cd git-data-analysis-project`

3. Open `data/sales.csv` to explore the dataset.
4. Read `notes/analysis-notes.md` for analysis notes.

## 6. Tools Used

- Git
- GitHub
- PowerShell
- CSV

## 7. Branching and Merging

A feature branch named `feature/monthly-sales-analysis` was created to practise branching and merging.

The main and feature branches modified the same analysis notes file, creating a merge conflict.

## 8. Merge Conflict Resolution

The merge involved the following commits:

- Main branch: `f87495e`
- Feature branch: `3137a0a`
- Merge commit: `18ca8c4`

The main branch contained initial sales figures:

- Total Sales: 224700
- Total Profit: 36300

The feature branch changed the formatting of the dataset information and removed those figures.

The final merged version retained the feature branch formatting, and the sales figures were not retained.

The merge commit has both original commits as its parents.

## 9. Git Commit History

```text
* f8c4671 docs: document merge conflict and git history
*   18ca8c4 merge: resolve conflict in sales analysis notes
|\  
| * 3137a0a feat: add monthly sales analysis notes
* | f87495e docs: update analysis goals on main branch
|/  
* 21dc932 docs: add project overview and setup instructions
* d9221f3 chore: add gitignore for unnecessary files
* 548c501 docs: add initial sales analysis notes
* eac987d data: add sample sales dataset
```

## 10. Author

Harshal Mahajan

## 11. Future Improvements

- Perform exploratory data analysis using Python and Pandas.
- Create sales visualizations.
- Build an interactive Power BI dashboard.
- Analyse regional and category-wise performance.
