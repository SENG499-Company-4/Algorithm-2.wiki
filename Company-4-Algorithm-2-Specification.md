# Section 1: Introduction

For class capacity prediction, Company Four explored several approaches to the problem. The approaches included network flow manipulation, clustering, and multiple linear regression. After discussing the complexity of the various approaches, the algorithm team decided on multiple linear regression. Multiple Linear Regression appeared to make the fewest, non negligible assumptions. Presented in the below specification are Data Flow Diagrams focused around multiple linear regression, along with communication mechanisms between the class capacity predictor and other components of the system. The specification may assist in future decisions around class capacity prediction, and may be altered in accordance with the developing project.

# Section 2: Data Flow Requirements

The data flow requirements section discusses two Data Flow Diagrams associated with the project. Moreover, a major data store of both data flow diagrams, the local database, will be further developed in this section.

## 2.1 Data Flow Diagrams
This section includes two separate Level 2 DFD diagrams that show the data flows and decision trees for the two modules of Algorithm 2. Those two modules are the Linear Coefficient Calculation module and the Capacity Predictor module.

### 2.1.1 Linear Coefficient Calculation Data Flow Diagram

![Weight Calculations drawio](https://user-images.githubusercontent.com/64812936/178069080-aed24ce1-6045-4735-a287-cc0acb8ed11d.png)

The above module is used to calculate linear coefficients, which are consequently used for determining the capacities associated with a given course. As motivation for discussing this Data Flow Diagram, consider the below equation:

![Screenshot from 2022-07-08 13-57-54](https://user-images.githubusercontent.com/64812936/178069347-6f299f1d-0a08-48a0-bc09-879427793187.png)

Of the equation, `n` represents the coefficient, which will be calculated by the Data Flow Diagram;  `x(n+1)th-year` represents enrollment numbers, which are grouped by academic year standing; and `course capacity year`  represents a course capacity. In other words, pre-computation of the coefficients permits efficient replacement of `x(n+1)th-year` with known enrollment numbers and calculation of a course capacity. For further discussion of this process, see section 2.2.2. 

Calculation of the coefficients requires multiple linear regression and the Data Flow Diagram is developed to promote multiple linear regression. Historical course data--mainly course sections queried by course code and subject--is taken from a local database and manipulated to highlight course enrollment size and offered year. By highlighting this data, the course section data can be joined with overall Software Engineering enrollment data using the year as the joining attribute. As an aside, Software Engineering enrollment data was also taken from the local database. After the join, data points can be created using overall enrollment as independent variables and section enrollment as dependent variables. Using the data points, multiple linear regression can be completed. The resulting linear coefficients are stored in the database.

### 2.2.2 Capacity Predictor Data Flow Diagram

![Prediction Flow drawio](https://user-images.githubusercontent.com/64812936/178070029-2a94d521-428a-41b1-a3bb-9fb2e7f240d6.png)

The above module is used to predict the course capacities based on a couple (read: 3) inputs. The current year enrolment numbers, the section to calculate a capacity for, and the weights which are calculated through linear regression. The input of calculated weights has branching logic in it. If these weights don’t currently exist for the current course, the Linear Coefficient Calculation module is called on the fly to calculate these weights. Once they are calculated, they are sent back to the capacity predictor module and stored in the local database. For clarification, the equation included in the previous section of this document (Section 2.1.1) defines these calculated weights as β and the current year enrollment would “plug-in” as the x-values. From there, it would be simply a series of multiplications and adds to calculate the estimated course capacity. This capacity is then sent to the backend’s database for storage and/or display on the front end.

## 2.3 Local Database Requirements
The local database does not conflict with the backend database; the local database only serves to assist the development team in course capacity prediction and stores information specific to that problem space. Note, this section does not define the schema for the local database, but highlights data objects to be stored in the local database.

### 2.3.1 Linear Coefficients
The linear coefficients (specified in the above included equation as β) are predicted by the linear regression library included with sklearn. These coefficients essentially cause each of the current year enrollment numbers to have different weight in affecting the current course being predicted. These, after being calculated the first time, are stored in the Local DB as they will not change until a new year of enrollment numbers is received.

### 2.3.2 Overall Enrollment Data
The overall enrollment data was provided as a small table by Professor Stephen Neville; the table, provided for the years 2014 to 2021, is about degree enrollment grouped by program year. The overall enrollment data is used as independent data in the multiple linear regression model.

### 2.3.3 Historical Course Data
The historical course data is data that includes all past course capacities for all past course offerings. This is used to perform the linear regression to find a pattern in past data such that future offerings will follow the linear pattern. This will be stored in the Local DB as this data will not be changed per year, with only the past year being added to the data.

# Section 3: Communication Protocols
All data in and out of this system will be through the API set up by the Company 4 Backend team. This API will be equivalent to the interface built by the Company 3 Backend team. 

## 3.1 Receiving Data from the Backend
The only data received from the backend would be the API call asking for a given course’s capacity. Otherwise, all data used in these calculations would be stored in our Local DB (refer to the two DFDs for further clarification of the data connections between the modules and the Local DB).

## 3.2 Sending Data to Backend
The system will return to the backend the predicted course capacity for the requested course(s). No other data will be communicated to the backend as everything else is contained within the Local DB.

# Section 4: Programming Language and Libraries
This algorithm will be implemented in Python, because of the availability of libraries for linear regression and their ease of use. The Python libraries implemented are Scikit-learn/Sklearn, Pandas and SQLite.

Scikit-learn is a machine learning library for Python that we are using to implement the linear regression model. This model will receive the independent and dependent variables and use them to train the model and predict future values.

Pandas is a Python library that is used for data handling. For our algorithm, we are using Pandas DataFrame data structure. This structure is useful for organizing course and enrolment data into easily understood and manipulated tables before it is used in the linear regression model.

SQLite is a lightweight database library to store and receive course data in a time and resource efficient manner. As a large amount of the algorithm’s runtime is used for receiving class data from large JSON files, implementing this library will dramatically increase the algorithm’s overall performance.

# Section 5: Additional Considerations
An additional consideration that deviates from the initial design ideas is supporting multiple courses in one call to the algorithm. The current idea was to only consider one course per call but the logic should be easily adaptable to potentially allow multiple courses to be predicted per call.