# Exam-result

# Examination Result and Grace-Mark Validation

## 1. Problem Statement

Develop a Python program to process marks obtained by students
across multiple subjects. Apply subject-wise pass criteria and
a specified grace-mark policy. Ensure that final marks do not
exceed maximum marks and generate the final classification.

## 2. Objectives

1. Accept marks for multiple subjects.
2. Validate maximum and pass marks.
3. Check subject-wise pass criteria.
4. Apply grace marks when permitted.
5. Prevent marks from exceeding maximum marks.
6. Calculate aggregate percentage.
7. Generate final examination classification.

## 3. Assumptions

1. At least one subject must be entered.
2. Maximum marks must be greater than zero.
3. Pass marks cannot exceed maximum marks.
4. Obtained marks cannot exceed maximum marks.
5. Grace marks are supplied by the user.
6. Grace marks are awarded only when the shortfall is
   within the permitted grace limit.
7. Grace marks are applied separately to each subject.
8. Final marks cannot exceed maximum marks.
9. If any subject remains failed after grace, the
   overall result is FAIL.

### Classification Rules

- First Class: 60% and above.
- Second Class: 50% to below 60%.
- Pass Class: 40% to below 50%.
- Fail: Any subject not meeting its pass criteria.

These are illustrative rules and can be modified
according to institutional regulations.

## 4. Algorithm

1. Start.
2. Input the number of subjects.
3. Input the maximum grace marks allowed.
4. For each subject:
   - Enter subject name.
   - Enter maximum marks.
   - Enter minimum pass marks.
   - Enter obtained marks.
5. Check whether obtained marks meet the pass criteria.
6. If the student fails:
   - Calculate the shortfall.
   - Check whether it is within the grace limit.
   - Award eligible grace marks.
7. Calculate final marks.
8. Check subject-wise pass status.
9. Calculate total marks and aggregate percentage.
10. Generate final classification.
11. Display the result.
12. Stop.

## 5. Flowchart

```mermaid
flowchart TD
    A([Start]) --> B[Input subject count and grace limit]
    B --> C[Enter subject details]
    C --> D{More subjects?}
    D -->|Yes| E[Input maximum, pass and obtained marks]
    E --> F{Obtained marks >= pass marks?}
    F -->|Yes| G[Grace = 0]
    F -->|No| H[Calculate shortfall]
    H --> I{Shortfall within grace limit?}
    I -->|Yes| J[Award eligible grace marks]
    I -->|No| K[Grace = 0]
    G --> L[Calculate final marks and status]
    J --> L
    K --> L
    L --> M[Store subject result]
    M --> D
    D -->|No| N[Calculate aggregate percentage]
    N --> O{All subjects passed?}
    O -->|No| P[Classification = FAIL]
    O -->|Yes| Q[Determine class using percentage]
    P --> R[Display final result]
    Q --> R
    R --> S([Stop])
```

## 6. Pseudocode

BEGIN

    INPUT number_of_subjects
    INPUT grace_limit

    FOR each subject

        INPUT subject_name
        INPUT maximum_marks
        INPUT pass_marks
        INPUT obtained_marks

        IF obtained_marks >= pass_marks THEN
            grace = 0
        ELSE
            shortfall = pass_marks - obtained_marks

            IF shortfall <= grace_limit THEN
                grace = MIN(shortfall, grace_limit,
                            maximum_marks - obtained_marks)
            ELSE
                grace = 0
            END IF
        END IF

        final_marks = obtained_marks + grace

        IF final_marks >= pass_marks THEN
            status = PASS
        ELSE
            status = FAIL
        END IF

    END FOR

    CALCULATE total_marks
    CALCULATE aggregate_percentage

    IF any subject failed THEN
        classification = FAIL
    ELSE IF percentage >= 60 THEN
        classification = FIRST CLASS
    ELSE IF percentage >= 50 THEN
        classification = SECOND CLASS
    ELSE IF percentage >= 40 THEN
        classification = PASS CLASS
    END IF

    DISPLAY results

END

## 7. Test Cases

Grace limit = 5 marks.

| Test | Subject | Maximum | Pass | Obtained | Grace | Final |
|---|---|---:|---:|---:|---:|---:|
| 1 | English | 100 | 40 | 38 | 2 | 40 |
| 1 | Maths | 100 | 40 | 65 | 0 | 65 |
| 1 | Science | 100 | 40 | 80 | 0 | 80 |
| 2 | English | 100 | 40 | 30 | 0 | 30 |
| 2 | Maths | 100 | 40 | 75 | 0 | 75 |
| 3 | English | 100 | 100 | 99 | 1 | 100 |
| 3 | Maths | 100 | 40 | 40 | 0 | 40 |

### Expected Results

| Test | Total | Percentage | Result |
|---|---:|---:|---|
| 1 | 185/300 | 61.67% | First Class |
| 2 | 105/200 | 52.50% | FAIL |
| 3 | 140/200 | 70.00% | First Class |

Test 3 verifies that grace marks do not exceed
the maximum marks.

## 8. Sample Input

Enter number of subjects: 3
Enter maximum grace marks allowed: 5

Subject 1
Subject name: English
Maximum marks: 100
Pass marks: 40
Obtained marks: 38

Subject 2
Subject name: Maths
Maximum marks: 100
Pass marks: 40
Obtained marks: 65

Subject 3
Subject name: Science
Maximum marks: 100
Pass marks: 40
Obtained marks: 80

## 9. Sample Output

EXAMINATION RESULT SUMMARY

Subject       Maximum   Pass   Original   Grace   Final   Status
English           100     40        38       2      40    PASS
Maths             100     40        65       0      65    PASS
Science           100     40        80       0      80    PASS

Total Marks Obtained : 185 / 300
Aggregate Percentage : 61.67%
Final Classification : FIRST CLASS

## 10. Conclusion

The Examination Result and Grace-Mark Validation program
successfully processes marks across multiple subjects.
It applies the specified grace-mark policy, validates
subject-wise pass criteria, prevents marks from exceeding
maximum limits, and generates the final classification.

The program simplifies examination result processing
using basic Python programming concepts.
