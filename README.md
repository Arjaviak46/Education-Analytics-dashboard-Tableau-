# **Education Analytics Dashboard**

### Dashboard Link: *https://public.tableau.com/app/profile/arjavi.kakulate/viz/Book1_17465344737280/Story1*
# 

## **Problem Statement**

Educational institutions often struggle to understand how various factors such as course performance, faculty effectiveness, demographic attributes, and enrollment trends influence overall academic outcomes.
This Tableau dashboard solves that gap by consolidating insights across:

* Course profitability
* Student demographics
* Faculty performance
* Enrollment distribution (geographic & seasonal)

The dashboard enables education administrators to:

* Identify high-revenue and high-success courses
* Detect faculty strengths and improvement areas
* Understand demographic factors that influence academic outcomes
* Track enrollment patterns across regions and seasons
* Compare performance across departments and student segments
* Optimize resource allocation and academic strategy

By integrating all these layers, the dashboard provides a **360° view of academic performance**, helping decision-makers focus on areas that improve student outcomes and institutional profitability.

# 

# **Steps Followed**

### **Step 1 : Imported the 4 datasets into Tableau**

Datasets included:

1. **Enrollment Dataset** (Region-wise student counts)
2. **Course Performance Dataset** (Revenue, success rate, profit margin)
3. **Faculty Dataset** (Qualification-wise performance scores)
4. **Demographic Dataset** (Gender × Income × Parent Education × Scholarship)

All files were cleaned and joined using appropriate **keys and relationships**.

# 

### **Step 2 : Performed Data Cleaning**

* Fixed null values in demographic attributes
* Standardized course names and departments
* Normalized revenue and profit fields
* Ensured consistent date formatting for enrollment trends
* Removed duplicate records during joins
* Verified numeric types (scores, revenue, profit margin)

# 

### **Step 3 : Created Relationships Between All 4 Datasets**

Join logic included:

* **Course_ID** → Course Performance
* **Faculty_ID** → Faculty Effectiveness
* **Student_ID** → Demographics
* **Region** → Enrollment Analysis

Established relationships ensured accuracy across filters and cross-sheet interactions.

# 

### **Step 4 : Built Visualizations**

#### **Enrollment Analysis by Region**

* Choropleth geographic map for India, Nepal, Bangladesh
* Region-wise student distribution
* Dynamic filter → Select Country
* Identified top enrolling states such as Gujarat (India) and Provinces 1 & 2 (Nepal)

#

#### **Seasonal Enrollment Analysis**

* Analyzed intake patterns across **Winter, Summer, Monsoon**
* Monthly enrollment split by gender
* Added seasonal color coding
* Identified seasonal spikes (e.g., Monsoon intake highest)

#

#### **Course Profitability Analysis**

Created a 3-part visualization for each course category:

1. **Revenue Generated**
2. **Success Rate (%)**
3. **Profit Margin (%)**

Categories analyzed:

* Social Sciences
* STEM
* Arts
* Business
* Health Sciences

Each section supports dropdown filter → **Select Course Category**

# 

#### **Faculty Effectiveness Analysis**

* Bar charts of faculty performance scores by qualification
* Masters, PhD, Bachelors
* Compared faculty strengths across departments
* Used color gradients to indicate effectiveness levels

# 

#### **Demographic Impact Analysis**

* Combined filters for:

  * Gender
  * Family Income (High/Medium/Low)
  * Parent Education Level
  * Scholarship Status

* Visualizes **Average Overall Score** for each demographic segment

* Helps identify equity gaps and performance disparities

# 

### **Step 5 : Combined Everything into a Unified Performance Dashboard**

A final dashboard was created with:

* Enrollment map
* Seasonal trend charts
* Course profitability panel
* Faculty effectiveness panel
* Demographic comparison graph

Interactive filters ensure cross-sheet interactivity.

# 

### **Step 6 : Designed Visual Layout & Formatting**

* Applied consistent color themes (blue-teal for enrollment, purple for faculty, green-teal for courses)
* Added titles, labels, legends & annotations
* Used containers for structured layout
* Ensured mobile/desktop responsiveness

# 

### **Step 7 : Published to Tableau Public**

The dashboard was shared via Tableau Public for accessibility.

# 

# **Snapshots of Dashboard**

<img width="1116" height="824" alt="Image" src="https://github.com/user-attachments/assets/0815b7d9-c6cc-47ff-a429-15e406513219" />

#### **Parameters used:**

<img width="153" height="153" alt="Image" src="https://github.com/user-attachments/assets/97558640-2d55-4243-b70b-3b6644c6c6e7" />

<img width="153" height="153" alt="Image" src="https://github.com/user-attachments/assets/d8bdea99-9e36-4f2d-8b00-56a614eae295" />

<img width="153" height="153" alt="Image" src="https://github.com/user-attachments/assets/e71e69ea-9ae8-40f1-b81a-dfbba09cc7ea" />

<img width="153" height="153" alt="Image" src="https://github.com/user-attachments/assets/c402a39d-a3d5-43b4-bd3d-c1ba7c0ffad3" />

<img width="153" height="153" alt="Image" src="https://github.com/user-attachments/assets/3d921305-4745-43d2-a60a-14dd928ef555" />


# 

# **Insights**

### **1) Enrollment Insights**

* Gujarat (India), Province 2 (Nepal), and Dhaka Division (Bangladesh) show the highest student enrollment.
* Seasonal analysis indicates **Monsoon intakes have the highest participation**.
* Male and female enrollment remains consistent, but **female enrollment increases during Winter intake**.

# 

### **2) Course Profitability Insights**

* STEM and Business courses generate the highest revenue.
* Arts and Health Sciences show **lower profit margins** despite moderate success rates.
* Courses like Advanced Mathematics & Computer Science have the **highest profitability**.

# 

### **3) Faculty Effectiveness Insights**

* PhD-qualified faculty outperform others (Avg ~77–78).
* Masters-qualified faculty show consistent performance (Avg ~75–77).
* Bachelors-qualified instructors show wider variance (Avg 70–76).
  → Indicates training/upskilling needs.

# 

### **4) Demographic Insights**

* **High-income students** consistently score higher regardless of gender.
* Students with **Graduate or Postgraduate parents** perform better.
* Scholarship recipients show **higher score variance** due to mixed academic backgrounds.
* Female students slightly outperform male students in most income categories.

# 

### **5) Key Findings**

* Major revenue is driven by STEM & Business streams.
* Demographics heavily influence performance → equity interventions needed.
* Faculty qualification strongly correlates with student success.
* Seasonal intake trends help optimize admissions planning.

# 

# **Conclusion**

This Tableau dashboard provides a **multi-layered analytical view** of educational performance across students, faculty, courses, and regions.
It helps institutions:

* Improve academic planning
* Optimize course offerings
* Support faculty development
* Enhance student success strategies
* Allocate resources effectively

By integrating four datasets into a single analytical system, the dashboard serves as a robust decision-making tool for school and university administrators.

# 
