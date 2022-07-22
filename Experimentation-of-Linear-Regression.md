# Experimentation of Linear Regression
The purpose of this document is to explore some of the experiments related to the use of Linear Regression for course capacity prediction. Two experiments will be explored in this document: the removal of first year courses when handling upper class courses and the prevention of intermingling fall/spring courses with summer courses. 

## First Year Removal
This experiment was done to both confirm the linear regression model was sufficient and also, to see if there were any improvements that could be made to the model. If the linear regression model was sufficient, the data surrounding first year standing should not have a major impact on fourth year or fifth year courses. The logic behind this claim is simple: it is extremely improbable that a first year student would take a fourth year course. In fact, most fourth year courses have a requirement for the student to be of fourth year standing or higher. To test this claim, a small change was made to the file `linear_regression.py`. The change is shown below:

```
# If the class matches code 4xx or 5xx, do not consider first years.
upperclass_year_match = re.search(r'[4-5][0-9][0-9].*?', class_name)
if upperclass_year_match:
    del enrolment_data['year1']
    programsize2021.pop(0)
```
In essence, a regex statement is used to match to courses with codes starting with four and five. If the course is a match, the enrolment data surrounding first year standing is neglected. Moreover, the program size for 2021 must have the first value popped. As expected, minimal change occurred after running this experiment, with only 12 courses having different capacities. The first half of the twelve courses is provided below. Note, percent differences are based on dividing regression by the last record * 0.10:

| Course      | Semester    | Normal Linear Regression   | Exp. Linear Regression  |  Last Record * 0.10 | Normal % diff | Exp. % diff |
| ----------- | ----------- |--------------------------  |-------------------------|---------------------| ------------- | ------------|
| ECE519B     | Fall        |   55                       |   58                    | 44                  | +25%          | +32%        |
| ECE569A     | Fall        |   95                       |   103                   | 83                  | +14%          | +24%        |
| SENG480B    | Fall        |   31                       |   33                    | 11                  | +181%         | +200%       |
| CSC421      | Spring      |   144                      |   143                   | 113                 | +27%          | +26%        |
| CSC425      | Spring      |   44                       |   52                    | 49                  | -10%          | +6%         |
| CSC446      | Spring      |   50                       |   51                    | 56                  | -11%          | -9%         |
| CSC466      | Spring      |   49                       |   50                    | 44                  | +11%          | +14%        |

It is worth noting any unexpected values related to the courses:
- *ECE519B*: For this course, the year 2019 had a capacity of 13 whereas 2018 had a capacity of 95. Only 2014 had relevant semester data.
- *ECE569A*: For this course, the data appeared to behave nicely.
- *SENG480B*: For this course, the 2020 data was only 10, while the 2018 data was 30. The 2020 data was most likely an outlier against the rest of the pattern
- *CSC421*: For this course, only the 2020 and 2014 data was for the Spring. The Fall capacities were far higher than the Spring capacity. Therefore, it could be argued that the normal linear regression model provided better values for the given data.
- *CSC425*: For this course, the data appeared to behave nicely (The 2020 data was slightly lower than the year before however).
- *CSC446*: For this course, the data appeared to behave nicely
- *CSC466*: For this course, the 2020 data is far lower than the other fields. In fact, two of the fields are above 50. 

The author of this experiment believes the small differences do not warrant the change, and the previous iteration was superior to the alternative. In almost all cases, the experimental capacity result was higher than both the normal linear regression model and the last year times 0.10. Covid may have altered the values, but the normal linear regression model appears to be the more malleable of the two models.

## Summer Courses Avoidance
