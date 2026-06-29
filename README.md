### Task info

```
1-Prepare a Power BI model with a star schema structure
2-Create DAX measures using variables to support business decision-making
3-Identify and analyze outliers and trends in attrition data
4-Develop clear and concise visualizations and dashboards in Power BI
5-Provide narrative and actionable recommendations based on data analysis
6-Demonstrate stakeholder insights communication and presentation skills, through a presentation Doc.
7-Based on tables you created in your Power BI star schema, demonstrate a SQL query that joins the employee fact table with the Department and Job Role dimension tables.
Calculate the attrition count and average Monthly Income for each Department and JobRole.
Sort the results by attrition count in descending order.
8-Using the provided dataset, demonstrate a python code to classify employees into experience levels based on their total working years: Junior (<5), Mid (5–9), and Senior (10+). Then, display a summary table with two columns: ExperienceLevel and EmployeeCount.
```

## 1-Prepare a Power BI model with a star schema structure
### Star Schema Model 
![image](./assets/model.png)

## 2-Create DAX measures using variables to support business decision-making
### DAX Measures 

#### Attrition Rate
```
Attrition Rate = 
    DIVIDE(
        CALCULATE([Employees],
            Dim_Attrition[Attrition] = "Yes"),
            [Employees]
)
```

#### AVG Salary
```
AVG Salary = AVERAGE('Fact'[MonthlyIncome])
```

#### AVG Tenure
```
AVG Tenure = AVERAGE('Fact'[YearsAtCompany])
```

#### Employees
```
Employees = COUNTROWS('Fact')
```

#### Number of Attrations
```
Number of Attrations = CALCULATE(COUNT('Fact'[AttritionID]) , Dim_Attrition[Attrition] == "YES")
```

#### Over Time
```
Over Time = CALCULATE(COUNTROWS('Fact'), 'Fact'[OverTime] = "Yes")
```

#### Retention Rate
```
Retention Rate = 1 - [Attrition Rate]
```

## 3-Identify and analyze outliers and trends in attrition data

1- I found the outlier in Employee Fact Table , the outlier is in the column "EmployeeNumber" with EmployeeNumber = 1506552.0

2- remove null values from "EmployeeNumber" column.

3- the number of Employees who work in the company is 1470.

4- the number of Employees who attrited is 237.

5- the attrition rate is 16.12%.

6- the number of Employees who work overtime is 416.

7- the average salary is 6502.

8- the average tenure is 7.

9- the department with the highest attrition rate is Research and Development.

10- the job role with the highest attrition rate is Laboratory Technician.

11- the age group with the highest attrition rate is 18-25 but it's small number of employees.

12- when the jobLevel is increased the attrition rate is decreased and that is make sense.

13- the age group with the highest attrition Employees is 25-35.

14- and i find the age group has the highest avg salary is 50-75 and the attrition rate in this group is the lowest i think becuse they are more loyal to the company because they spend a big part of their life in the company also i find from my analysis that the employees who spend more then 10 years in the company have the lowest attrition rate.

15- the age group 18-35 this is a group of employees who most attrited and we must focues with them, I think the cause with this age group is the lack of experience and they want increase in salary, or they want to get more experience with different companies or the company culture with this age group must be more atractive for them.

16- and find the the males and not married is the most attrited employees and they have a lowest AVG salary so i think they are most likely to attrite becuase they are single and they want to get more salary or they want to get married and they want to increase their income to make a family so we must focues with them and give him a more benifits and try to increase their income or give him a reason to stay.


17- also i found from my analysis that the employees who get more PercentSalaryHike is not attrited and this is make sense because they get a big increase in salary so they will be more loyal to the company.


18- i calculate the avrage satisfaction to see the relation between the job satisfaction and the attrition rate and i found that the employees who have low job satisfaction that is a group of employees who are most likely to attrite from the company, the satisfaction levels are 1 and 2 but the attrition rate increased when the job satisfaction increased.

19- also i found the employees who get a businessTravel frequently is the most attrited employees and i think the cause is that they travel a lot and they get tired from traveling and they want to stay in one place and have a stable life.

## 4-Develop clear and concise visualizations and dashboards in Power BI

![image](./assets/Page1.png)
![image](./assets/Page2.png) 


## 5-Provide narrative and actionable recommendations based on data analysis.

### Main Points:
1. **Overall Attrition**: The company experiences a **16.12%** attrition rate, with **237 out of 1,470 employees** leaving.
2. **Financial Impact**: A total of **$13,614,492** is spent annually on salaries for employees who have left.
3. **Key Demographics at Risk**:
    - **Age Group**: Employees aged **18-35** show the highest attrition.
    - **Gender & Marital Status**: Single males are a high-risk group, often with lower average salaries or not satisfied with their job.
4. **Departmental Deep Dive**:
    - **Research & Development**: Faces the highest attrition (approx. **133 employees**).
      - *Sub-group Risk*: **Laboratory Technicians** are the most affected role.
      - *Financial Impact in R&D*: Approximately **$6,556,488** spent on departed R&D staff.
    - **Sales**: Experiences the highest financial loss due to high salaries (approx. **$6,522,936** on departed staff).
5. **Contributing Factors**: 
    - **Work-Life Balance**: High business travel frequency is strongly correlated with attrition the employees who travel frequently is have highest percent of attrition.
    - **Job Satisfaction**: Employees with low job satisfaction scores (1-2) are more likely to leave.
    - **Compensation**: Higher salary increases (**PercentSalaryHike**) correlate with higher retention.

### Specific Recommendations:
1. **Retention Programs for High-Risk Groups**:
   - **Target**: Single males, aged 18-35, in the R&D department.
   - **Action**: Implement competitive salary adjustments, performance-linked bonuses, and "stay interviews" to understand them and try to reach a solutions.

2. **Optimize Business Travel Policy**:
   - **Observation**: Employees traveling frequently are prone to burnout and high attrition rate also the employees who live far from the company more then 10 kilometers have the highest attrition rate and this is make sense for us, so we can do a hybrid work system, we can provide additional compensation for the employees who live far from the company.
   - **Action**: Consider implementing flexible work-from-home options for non traveling days, or providing additional compensation/leave for frequent travelers.

3. **Boost Job Satisfaction in R&D**:
   - **Observation**: The Laboratory Technician role in R&D has high attrition despite having employees with 10+ years of experience.
   - **Action**: Review the career progression paths, workload, and recognition programs for technicians. Ensure their experience is valued and compensated appropriately.

4. **Strategic Compensation and Promotion Reviews**:
   - **Observation**: Employees who receive higher percentage salary hikes or hold higher job levels tend to stay longer in the company.
   - **Action**: Conduct annual salary and promotion reviews with a focus on retention-linked increments and clear career development pathways, especially for critical roles and high-potential employees.

5. **Morale and Culture Initiatives**:
   - **Observation**: Low job satisfaction is a predictor of attrition.
   - **Action**: Implement regular pulse surveys, improve management training to foster better team dynamics, and enhance employee engagement activities.


## 6-Demonstrate stakeholder insights communication and presentation skills, through a presentation Doc.

## 7-Based on tables you created in your Power BI star schema, demonstrate a SQL query that joins the employee fact table with the Department and Job Role dimension tables.
Calculate the attrition count and average Monthly Income for each Department and JobRole.
Sort the results by attrition count in descending order.

```
SELECT
    dep.Department,
    HR.JobRole,
    AVG(MonthlyIncome) AS AvgMonthlyIncome,
    SUM(CASE
            WHEN A.Attrition = 'Yes' THEN 1
            ELSE 0
        END ) AS AttritionCount
FROM Fact AS F
LEFT JOIN Dim_department AS dep
    ON F.DepartmentID = dep.DepartmentID
LEFT JOIN Dim_jobRole AS JR
    ON F.JopRoleID = JR.JopRoleID
LEFT JOIN Dim_Attrition AS A
    ON F.AttritionID = A.AttritionID
GROUP BY
    dep.Department, JR.JobRole
ORDER BY
    AttritionCount DESC;
```

## 8-Using the provided dataset, demonstrate a python code to classify employees into experience levels based on their total working years: Junior (<5), Mid (5–9), and Senior (10+). Then, display a summary table with two columns: ExperienceLevel and EmployeeCount.

I ran the code at Google Colab.

Here is the notebook link you can run it by clicking the link:

[Google Colab Notebook](https://colab.research.google.com/drive/1yCrvlz6S2220YA_lIxOidqn-jivQPQ9u?usp=sharing)

![alt text](./assets/Google_Colab.png)






