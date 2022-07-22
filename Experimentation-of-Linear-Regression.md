# Experimentation of Linear Regression
The purpose of this document is to explore some of the experiments related to the use of Linear Regression for course capacity prediction. Two experiments will be explored in this document: the removal of first year courses when handling upper class courses and the prevention of intermingling fall/spring courses with summer courses. 

## First Year Removal
This experiment was done to both confirm the linear regression model was sufficient and also to see if there were any improvements that could be made to the model. If the linear regression model was sufficient, the data about first year standing should not have a major impact on fourth year or fifth year courses. The logic behind this claim is simple: it is extremely improbable that a first year student would take a fourth year course. In fact, most fourth year courses have a requirement for the student to be of fourth year standing or higher. To test this claim, a small change was made to the file `linear_regression.py`. The change is shown below:

```
# If the class matches code 4xx or 5xx, do not consider first years.
upperclass_year_match = re.search(r'[4-5][0-9][0-9].*?', class_name)
if upperclass_year_match:
    del enrolment_data['year1']
    programsize2021.pop(0)
```
In essence, a regex statement is used to match courses with codes starting with four or five. If the course is a match, the enrolment data for first year standing is neglected. Moreover, the program size for 2021 must have the first value popped. As expected, minimal change occurred after running this experiment, with only 12 courses having different capacities. The first half of the twelve courses is provided below. Note, percent differences are based on dividing the linear regression values by the `last record * 0.10`:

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
- *SENG480B*: For this course, the 2020 data had a capacity of 10, while the 2018 data had a capacity of 30. The 2020 data was most likely an outlier against the rest of the data.
- *CSC421*: For this course, only the 2020 and 2014 data was for the Spring. The Fall capacities were far higher than the Spring capacities. Therefore, it could be argued that the normal linear regression model provided better values for the given data (the normal regression model was higher than the experiment's).
- *CSC425*: For this course, the data appeared to behave nicely (The 2020 data was slightly lower than the year before however).
- *CSC446*: For this course, the data appeared to behave nicely.
- *CSC466*: For this course, the 2020 data is far lower than the other fields. In fact, two of the fields are above 50, while 2020 was 10. 

The author of this experiment believes the small differences do not warrant a code change, and the previous iteration was superior to the alternative. In almost all cases, the experimental capacity result was higher than both the normal linear regression model and the last year times 0.10. Covid may have altered the 2020 values, but the normal linear regression model appears to be the more precise of the two models.

## Summer Courses Avoidance
This experiment centres around the claim that summer courses have different capacities than their fall/spring alternatives, and therefore, the linear regression model may be incorrectly influenced by the summer semesters. For example, a fall course may be missing a year (e.g., 2018), but the course had been offered in the summer during 2018. The capacity for the summer session may be far smaller than the other fall sessions. Because the linear regression model is L1-regression, the summer session may have too much influence and provide incorrect results. In those cases, it may be better to ignore the summer sessions. However, we want to keep as many data points as possible and therefore, will not change code or remove data points unless absolutely necessary. To run this experiment, `self.semesters` was no longer a global variable, and the summer semester was popped if the given course is in the fall/spring. After running the code and checking for differences, the following was determined:
![Screenshot from 2022-07-21 22-17-32](https://user-images.githubusercontent.com/64812936/180367989-32d66a97-61cb-4a36-abe1-aeaa5d473b4a.png)

In other words, removing the summer courses had no effect on the predicted course capacities. This makes sense, because the summer semesters are limited in their available courses. Because the algorithm first looks at fall and spring courses, `yearsMissing` would most likely be occupied by those semesters. Moreover, if a course is quite abstract and rarely scheduled, it is unlikely that the course had been offered in the summer but not in the fall or spring semesters. This experiment confirmed the association between fall and spring semesters. The results of this experiment suggest no further actions are required.

As an aside, the author of this report decided against removing Fall/Spring data while looking at Summer courses. Given the rarity of summer electives, there would be very few data points if Fall/Spring was removed, and the capacities would be reduced to taking the mean (for two data points) or taking the value * 0.10 (for one data point). The Fall/Spring semesters are necessary padding for the linear regression model. For example, the summer session of CSC 529 would be 11 if Fall/Spring was removed and the last summer data was collected in 2014. Also, some additional courses would be given the default value. While some courses did arguably see improvement, the risk of just sending default values was too high. This approach may have more promise if there was sufficient data.

While the pull request associated with these experiments has been closed, the relevant text files can still be found here: [PR](https://github.com/SENG499-Company-4/Algorithm-2/pull/58)


