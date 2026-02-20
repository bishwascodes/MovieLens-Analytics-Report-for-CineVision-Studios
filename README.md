[![Review Assignment Due Date](https://classroom.github.com/assets/deadline-readme-button-22041afd0340ce965d47ae6ef1cefeee28c7c493a6346c4f15d667ab976d596c.svg)](https://classroom.github.com/a/wUuTtuFD)
# Math 3080 - Midterm Project: MovieLens Analytics Report

## Project Scenario

**FROM:** Michael Olson, VP of Content Strategy, CineVision Studios  
**TO:** Data Analytics Team  
**RE:** Strategic Content Analysis for 2026 Production Planning

---

Dear Analytics Team,

As we plan our 2026-2027 production slate, we need data-driven insights to guide our investment decisions. We've obtained the MovieLens dataset containing one million user ratings, and I need you to analyze this data to answer critical business questions.

Your analysis will directly inform:
- Which genres to prioritize in our upcoming productions
- Target demographic profiles for different content types
- Marketing strategies based on audience preferences
- Budget allocation across different genre categories

Please prepare a comprehensive report (5-7 pages) that includes:
1. **Executive Summary** - Key findings and recommendations
2. **Data Overview** - Description of the dataset and any cleaning/preparation performed
3. **Analysis Results** - Detailed findings with supporting visualizations
4. **Business Recommendations** - Actionable insights for our production strategy
5. **Appendix** - Code and technical details

Best regards,  
Michael Olson

---

## Project Requirements

### Data Sources

You have access to three datasets from the MovieLens collection:

* **Movie Data:** https://raw.githubusercontent.com/wesm/pydata-book/3rd-edition/datasets/movielens/movies.dat
* **Ratings Data:** https://raw.githubusercontent.com/wesm/pydata-book/3rd-edition/datasets/movielens/ratings.dat
* **User Data:** https://raw.githubusercontent.com/wesm/pydata-book/3rd-edition/datasets/movielens/users.dat
* **Documentation:** https://github.com/wesm/pydata-book/blob/3rd-edition/datasets/movielens/README

### Technical Requirements

Your analysis must demonstrate proficiency in:

1. **Data Cleaning & Preparation**
   - Handle missing values appropriately
   - Check for and address duplicate entries
   - Validate data types and formats
   - Document any anomalies or data quality issues

2. **Data Wrangling**
   - Parse and separate the pipe-delimited genre field
   - Use `get_dummies()` or similar techniques for genre analysis
   - Create derived variables as needed (e.g., age groups, rating categories)
   - Reshape data appropriately for analysis

3. **Data Integration (Joins)**
   - Merge ratings with movie information
   - Merge ratings with user demographic data
   - Ensure proper join types and validate merged results

4. **Pivot Tables & Aggregations**
   - Create meaningful summary statistics
   - Use groupby operations effectively
   - Generate pivot tables for multi-dimensional analysis

5. **Data Visualization**
   - Create at least 5 professional-quality graphs
   - Use appropriate chart types for different analyses
   - Include clear labels, titles, and legends
   - Ensure visualizations support your narrative

### Analysis Questions to Address

Your report must provide clear, data-driven answers to the following questions:

#### 1. Genre Performance Analysis
- Which genres receive the highest average ratings?
- Which genres are most popular (by number of ratings)?
- Are there genres that are highly rated but underrepresented in our dataset?
- How do genre combinations (movies with multiple genres) perform compared to single-genre films?

#### 2. Demographic Insights
- What is the demographic profile (age, gender, occupation) of users who rate each genre?
- Do different age groups show preference for different genres?
- Are there gender differences in genre preferences or rating behaviors?
- Which occupations are most engaged with film ratings, and what do they watch?

#### 3. Rating Patterns
- What is the distribution of ratings across the dataset?
- Do certain demographics rate more critically (lower average ratings)?
- Are there genres with high variance in ratings (polarizing content)?
- How many ratings does the typical movie receive?

#### 4. Time-Based Analysis
- When are ratings most commonly submitted? (Note: timestamp is Unix time)
- Are there temporal patterns in rating behavior?

#### 5. Strategic Recommendations
- Based on your analysis, which 3 genres should CineVision prioritize for production?
- What target demographics should marketing focus on for each priority genre?
- Are there underserved audience segments that represent opportunities?
- What specific content characteristics correlate with high ratings?

### Report Format

**Submission Options:**
1. **PDF Report** (5-7 pages) + separate .py or .ipynb code file
2. **Jupyter Notebook** (.ipynb) with:
   - Narrative report in markdown cells (equivalent to 5-7 pages)
   - Code in appendix at the end
   - All visualizations embedded in appropriate sections

**Report Structure:**
1. **Executive Summary** (0.5-1 page)
2. **Data Overview & Methodology** (1-1.5 pages)
3. **Analysis & Findings** (2-3 pages with visualizations)
4. **Business Recommendations** (1-1.5 pages)
5. **Appendix: Code** (does not count toward page limit)

### Grading Criteria

| Component | Points | Criteria |
|-----------|--------|----------|
| Data Cleaning & Quality | 15 | Proper handling of data issues, validation, documentation |
| Data Wrangling | 15 | Effective use of transformations, genre separation, derived variables |
| Joins & Integration | 15 | Correct merging of datasets, no data loss, proper validation |
| Pivot Tables & Aggregations | 15 | Meaningful summaries, correct calculations, insightful groupings |
| Visualizations | 15 | Quality, appropriateness, clarity, professional appearance |
| Analysis Depth | 10 | Thorough exploration, pattern identification, statistical rigor |
| Business Insights | 10 | Actionable recommendations, strategic thinking, clear communication |
| Report Quality | 5 | Organization, writing quality, professional presentation |
| **Total** | **100** | |

### Helpful Resources

- McKinney, *Python for Data Analysis* (Chapters 7, 8, 10)
  - Data Cleaning: https://wesmckinney.com/book/data-cleaning.html
  - Data Wrangling: https://wesmckinney.com/book/data-wrangling.html
  - Data Aggregation: https://wesmckinney.com/book/data-aggregation.html
- Pandas Documentation: https://pandas.pydata.org/docs/
- Matplotlib/Seaborn for visualization

### Tips for Success

1. **Start Early**: Data cleaning often reveals unexpected issues
2. **Document Everything**: Your report should explain what you did and why
3. **Validate Your Work**: Check that joins don't lose data and that aggregations make sense
4. **Tell a Story**: Your visualizations should support a coherent narrative
5. **Think Like a Business Analyst**: Connect technical findings to business value
   * Think of the CRISP-DM standard
6. **Cite Your Methods**: Explain your analytical choices
7. **Proofread**: Professional reports have no typos or unclear explanations
