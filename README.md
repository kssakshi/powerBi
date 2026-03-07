 EdTech Course Analysis — Power BI Dashboard
 A data-driven Power BI dashboard built for an EdTech startup to uncover growth opportunities in recorded lectures, with a primary focus on category-wise analysis.
 *Project Overview*
An EdTech startup aiming to grow its recorded lecture offerings collected data from various online education platforms. This Power BI project transforms that raw data into a **single-page, interactive dashboard** with 10 visuals, a custom Word Cloud, and two slicers — all designed to support strategic content decisions.
Problem Statement

The startup needed answers to 9 business questions, all with a **category-first lens**:

1. **Course Type Distribution** — What types of courses exist across categories, and how many courses exist per category and sub-category?
2. **Average Views** — What are the average views per category, sub-category, and language?
3. **In-Demand Skills** — Which skills are most commonly taught per category, aligned with job market demand?
4. **Language Distribution** — How are courses distributed across languages?
5. **Language Preferences (Top 5 Categories)** — For the top 5 categories by viewer preference, what languages do learners prefer?
6. **Subtitles vs. Views** — Does the availability of subtitles influence the number of views?
7. **Top 3 Instructors** — Who are the top 3 instructors per category and sub-category by rating? *(Static visual)*
8. **Course Duration vs. Views** — How does course length relate to viewership?
   - Month-based courses → **1 month = 60 hours**
   - Flexible schedule courses → standardised to **200 hours**
9. **Skill Variety vs. Viewership** — Does offering a wider variety of skills within a category/sub-category impact views?

Data Model

The dashboard is built on **two tables**:

### `Online_Courses` (Primary Table)
| Column | Description |
|---|---|
| `CourseID` | Unique identifier for each course |
| `Category` | Primary subject category |
| `Sub-Category` | Topic area within the category |
| `Course Type` | Type of course (e.g., Course, Specialisation, Professional Certificate) |
| `Language` | Language of instruction |
| `Skills` | Skills taught (comma-separated) |
| `Number of viewers` | Total views for the course |
| `Subtitles_lang_count` | Count of subtitle languages available *(derived column)* |
| `Duration_in_Hours` | Standardised course duration in hours *(derived column)* |
| `Count of Skills` | Number of distinct skills per course *(derived column)* |
| `Rank_category_by_avg_views` | Rank of category by average views *(DAX measure)* |

### `Teachers_table` (Supporting Table)
| Column | Description |
|---|---|
| `Instructors` | Instructor name |
| `Instructor_rating` | Average rating of the instructor |
| `Sub-Category` | Sub-category the instructor teaches in |

Data Cleaning & Transformation

All cleaning and transformation was performed in **Power Query**:

**Duration Standardisation**
- Courses listed in months → converted as **1 month = 60 hours**
- Courses with a **flexible** schedule → standardised to **200 hours**
- A new column `Duration_in_Hours` was created with all durations as a unified numeric value

**Subtitle Processing**
- The raw subtitles column (comma-separated language list) was parsed to create `Subtitles_lang_count` — a numeric count of how many subtitle languages each course offers

**Skills Processing**
- Skills were stored as comma-separated values
- A `Count of Skills` column was derived to measure skill variety per course

**DAX Measure — Category Ranking**
- `Rank_category_by_avg_views` was created using DAX (`RANKX`) to rank categories by average viewer count, enabling the Top 5 category filter for language preference analysis

**Data Quality**
- Duplicate and null records handled during Power Query transformation
- Language values normalised for consistent grouping
- Dashboard Visuals — What Was Built

The dashboard is contained on **Page 1** with **12 visual elements** and uses a teal/blue background theme.

### Slicers (Interactive Filters)
| Slicer | Field | Purpose |
|---|---|---|
| Category Slicer | `Online_Courses.Category` | Filters all visuals by category |
| Sub-Category Slicer | `Teachers_table.Sub-Category` | Filters the instructor table by sub-category |

---

### Visual 1 — Popular Courses *(Bar Chart)*
- **Fields:** `Course Type` (axis) | `Count of CourseID` (values)
- **Sorted:** Descending by course count
- **Purpose:** Shows the distribution of course types across categories to reveal which formats are most prevalent and where gaps exist

---

### Visual 2 — Average Course Viewers by Language and Sub-Category *(Clustered Column Chart)*
- **Fields:** `Sub-Category` (axis) | `Language` (legend) | `Sum of Number of viewers` (values)
- **Purpose:** Reveals viewer engagement patterns by language within each sub-category, guiding content localisation decisions

---

### Visual 3 — Demanding Skills *(Word Cloud)*
- **Field:** `Skills`
- **Purpose:** Visually highlights the most frequently taught skills across the dataset — larger words = higher frequency, making in-demand skills immediately apparent at a category level

---

### Visual 4 — Course Distribution by Language *(Pie Chart)*
- **Fields:** `Language` | `Count of CourseID`
- **Sorted:** Descending by course count
- **Purpose:** Illustrates the proportion of courses available in each language to identify language coverage gaps

---

### Visual 5 — Top 5 Categories: Language Preferences *(Matrix Table)*
- **Fields:** `Category` (rows) | `Language` (columns) | `Rank_category_by_avg_views` (values)
- **Purpose:** For the top 5 categories ranked by average views, shows how learner language preferences vary — enabling targeted localisation strategy

---

### Visual 6 — Average Viewers by Subtitle Language Count *(Line Chart)*
- **Fields:** `Subtitles_lang_count` (X-axis) | `Sum of Number of viewers` (Y-axis)
- **Purpose:** Investigates the relationship between subtitle availability (measured as count of subtitle languages offered) and viewer engagement

---

### Visual 7 — Top Instructors by Rating *(Static Table)*
- **Fields:** `Instructors` | `Instructor_rating`
- **Sorted:** Descending by `Instructor_rating`
- **Filtered by:** Sub-Category slicer
- **Purpose:** Identifies top-performing instructors per sub-category based on rating — presented as a static table so clients can directly use it to approach educators for content partnerships

---

### Visual 8 — Average Viewers by Course Duration *(Line Chart)*
- **Fields:** `Duration_in_Hours` (X-axis) | `Count of Number of viewers` (Y-axis)
- **Purpose:** Explores how course length (standardised to hours) correlates with viewer count, helping determine optimal course duration per category

---

### Visual 9 — Skill Variety vs. Viewership *(Matrix Table)*
- **Fields:** `Category` | `Sub-Category` | `Min(Count of Skills)` | `Count of Duration_in_Hours`
- **Sorted:** Ascending by Category
- **Purpose:** Examines whether categories/sub-categories with a greater variety of skills taught attract more viewership

---

### Visual 10 — Branding & Background *(Textbox + Static Images)*
- Custom teal background images for professional dashboard aesthetics
- Textbox used for dashboard title/header

---

## Key Insights

Based on the structure and visuals built in the dashboard:

1. **Course Type Concentration** — Certain categories are dominated by a single course type, revealing opportunities to introduce specialisations or professional certificates where learner demand is high

2. **Language Gap** — English dominates course availability; however, the column chart reveals specific sub-categories attract significant viewers from non-English languages — a clear content expansion opportunity

3. **In-Demand Skills** — The Word Cloud makes it visually clear which skills appear most across the platform; these are the skills the startup should prioritise when commissioning new instructors

4. **Subtitles Drive Viewership** — The line chart shows a positive relationship between the number of subtitle languages and total views, confirming that accessibility directly boosts engagement

5. **Top Instructor Insights** — The static instructor table, filterable by sub-category, enables the client to immediately identify which educators to approach for partnerships — sorted by rating for reliability

6. **Duration Sweet Spot** — The duration vs. views line chart reveals that viewer count varies significantly across course lengths — certain durations consistently outperform, which should guide content planning

7. **Skill Variety Matters** — The matrix comparing skill count to viewership indicates that sub-categories with broader skill coverage tend to attract more views, suggesting learners value comprehensive content.

 ### Tools & Technologies

| Tool | Purpose |
|---|---|
| **Power BI Desktop** | Dashboard development and visualisation |
| **Power Query (M Language)** | Data cleaning, duration standardisation, subtitle parsing |
| **DAX** | `RANKX` measure for Top 5 category ranking; aggregations |
| **Word Cloud Custom Visual** | Skill frequency visualisation |
| **Kaggle** | Data source |

### License
This project is for educational and portfolio purposes.
Data sourced from Kaggle
