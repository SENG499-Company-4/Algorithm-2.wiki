## Written Description
This is an API for SENG499 Capstone Company 3 & 4. The request input body and response output body are identical, the only thing that changes is the `capacity` attribute. If it is 0, it will be updated to the Algorithm's predicted value. If it is non-zero, it will not be updated (assumed that it has been manually edited or current prediction should not be updated).

## Path and Response
There is only one path associated with the algorithm. The path is `/predict_class_size`; given an input list of courses and there class sizes, the algorithm will predict class sizes on classes with no predicted class size yet. The `POST` request and responses are documented with `SwaggerAPI`:

```
  "paths": {
    "/predict_class_size": {
      "post": {
        "summary": "predicts the class size for input courses",
        "description": "Given an input list of courses and there class sizes, predict class sizes on classes with no predicted class size yet",
        "operationId": "predictClassSizes",
        "requestBody": {
          "description": "list of classes to predict class sizes for",
          "content": {
            "application/json": {
              "schema": {
                "type": "array",
                "items": {
                  "$ref": "#/components/schemas/CourseObject"
                }
              }
            }
          }
        },
        "responses": {
          "200": {
            "description": "classes predicted successfully",
            "content": {
              "application/json": {
                "schema": {
                  "type": "array",
                  "items": {
                    "$ref": "#/components/schemas/CourseObject"
                  }
                }
              }
            }
          },
          "400": {
            "description": "invalid input, object invalid"
          }
        }
      }
    }
  }
```

## Course Objects
As expected, an array of `CourseObjects` are used by the API. A `CourseObject` requires several fields, including `capacity`, `code`, `seng_ratio`, `subject`, and `term`. The `CourseObject` is documented with `SwaggerAPI`:

```
"CourseObject": {
        "required": [
          "capacity",
          "code",
          "seng_ratio",
          "subject",
          "term"
        ],
        "type": "object",
        "properties": {
          "subject": {
            "type": "string",
            "example": "SENG"
          },
          "code": {
            "type": "string",
            "example": "499"
          },
          "seng_ratio": {
            "type": "number",
            "description": "Ratio for number of SENG students to have allocated to the total course size: default 0.75 otherwise input ratio [0-1]",
            "example": 0.75
          },
          "term": {
            "type": "string",
            "description": "Which semester this course is to be offered for",
            "enum": [
              "FALL",
              "SPRING",
              "SUMMER"
            ]
          },
          "capacity": {
            "type": "integer",
            "description": "Predicted Capacity for a course: default 0 --> Alg2 will predict and replace number, otherwise no prediction and number stays the same in output",
            "example": 45
          }
        }
      }
```

An example of a `CourseObject` array used for the `POST` request is demonstrated below. Note, the capacities are non-zero, and therefore, the courses will not be updated by the Algorithm:
```
[ 
    { "subject": "SENG", 
      "code": "499", 
      "seng_ratio": 0.75, 
      "semester": "FALL", 
      "capacity": 45 
    }, 
    { "subject": "CSC", 
      "code": "111", 
      "seng_ratio": 0.75, 
      "semester": "FALL", 
      "capacity": 189 
    }
]
```