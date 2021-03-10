# 1. What you did well (in addition to the last sprint)

## 1.1. General

* Have a changelog. Well done!

## 1.2. Software Architecture Description

* Excellent introduction


# 2. What you need to improve

## 2.1. General

* If you use the v1.1 tag for Sprint 2, all the documents should have this tag in the name for consistent.
* **_Table of contents doesn’t have bookmarks. Cannot quickly navigate between parts (Risk management plan, SAD, UI Prototype)_**

Example:
![toc](https://i.imgur.com/FQChD11.png)


## 2.2. Features, requirements and User stories

* **_The list of selected user stories should have a hierarchy structure (Feature > Requirements > User Stories)_**

## 2.3. Release plan

* Incorrect information in the release plan. If the format is not correct using a PDF file, you can submit the document using an Excel file or an OpenDocument Spreadsheet file.

![release plan](https://i.imgur.com/R1ff3WS.png)

* What is the difference between `Front-end Inventory` tasks in Sprint 1 and Sprint 2?
* 19 open issues listed in Sprint 2 board, but not reported in Release plan as overdue.

## 2.4. Software Architecture Description

* Weird format in ToC

![format](https://i.imgur.com/519NbNY.png)

![format](https://i.imgur.com/djjQ7EN.png)

* Weird format throughout the documents. Your team needs to be more careful before submitting the document.

![format](https://i.imgur.com/VKmZMs1.png)

* **_The domain model seems to be incomplete/not include the useful information (no package information). There is no description for the domain model._** [Ref](https://drive.google.com/file/d/1mBRearbqQ6umfu89fFwrO3FrtqSrQXhs/view?usp=sharing)
* **_The class diagram should be in the Development view. The description is too general_**
* Incorrect diagram label (2 `Figure 13`)
* **_The first `Figure 13`, no explanation for `Elastic container service cluster`. Is this specific for AWS, or it's a common service that has a different name in AWS? This diagram should be in the Deployment view_**
* **_The second `Figure 13`, no server information in the Deployment diagram. There is no description too._**
* **_The Package diagram should be in the logical view._**
* The sequence diagrams seem to be incorrect (the lifetime of the process)
* Wrong notation for Use-case diagrams
* **_Why 3.10 sources in `Bibliography` section_**

## 2.5. Risk management plan

* The revision number seems inconsistent with the tagged use (v1.1). I don't understand what is `late Version 11/30/06`
* Table 3 should be on a single page
* The list of risks should be in a separate document, preferably Excel or OpenDocument Spreadsheet format.

## 2.6. UI Prototype

* **_Missing mockups for `Front-end quality control management`, `User management` and `Product Pipeline Creation` feature_**
* **_The mockups included for Sprint 3 (`Manager Dashboard` and `User stats Dashboard`) is not listed as selected features for Sprint 3 in release plan_**

## 2.7. Testing plan

* Version is still 1.0
* Extremely high code coverage planned. You need to make sure you can achieve this target when submitting your deliverable.

## 2.8. Defect tracking report

* Incorrect format. I cannot read the information.
* Some defects are not assigned.
* There is no link to the issue on Github

## 2.9. Source code

### 2.9.1. Back-end

#### 2.9.1.1. After team triage

* Project structure makes it difficult to be recognized by common IDEs
* Not following coding convention

> Example
> 
> ![issue](https://i.imgur.com/8KPh4xI.png)

#### 2.9.1.2. Before team triage

* **_Still cannot run the app using the instruction in the wiki. There are errors in the source code_**

![error](https://i.imgur.com/76CzNsR.png)

* **_All test failed_**

![test failed](https://i.imgur.com/5DRhuLq.png)

* **_Have coding convention, but some rules are not conformed_**

![rules](https://i.imgur.com/3KIajg3.png)

### 2.9.2. Front-end

* The folder of back-end project should be located under the root folder

## 2.10. Source code checklist

- [] Quality of source code reviews - No code quality implementation

- [x] correct use of design patterns - Multiple design patterns are in use, but no explanation or justification.

- [] respect to code conventions - Have coding convention, but not following with fully.

- [] design quality as measured by number of classes/packages, module size, coupling, cohesion - None

- [x] quality of source code documentation - Good source code documentation, but poor SAD

- [x] refactoring activity documented in 
 commit messages - ok

- [x] quality/detail of commit messages - okay

- [x] use of feature branches - ok

- [x] atomic commits - ok

- [x] linking of commits to bug reports/
 features - ok

# 3. Marks

| Content | Max marks | Earned |
|-|-|-|
| Sprint 2 deliverables:<br>New Deliverables:<br>1. Defects tracking report<br>2. Release Plan (Sprint #3 planning)<br>3. UI modeling of Sprint #3 user stories<br>Updated deliverables: SAD, USB, RMP, Testing Plan | 20 | 19 |
| - Updated/Changed User Stories + Risks | 2 | 2 |
| - Updated Software Architecture: Class diagram | 2 | 1 |
| - Release Plan for Sprint #3 | 2 | 2 |
| - Testing Report: unit tests for the implemented code | 2 | 2 |
| - Updates on the UI Prototypes based on project owner feedback + New UI prototypes | 3 | 3 |
| - Software Implementation of planned user stories + Bug reports/fixing:<br>  + Quality of source code reviews<br>  + correct use of design patterns<br>  + respect to code conventions<br>  + design quality as measured by number of classes/packages, module size, coupling, cohesion<br>  + quality of source code documentation<br>  + refactoring activity documented in commit messages<br>  + quality/detail of commit messages<br>  + use of feature branches<br>  + atomic commits<br>  + linking of commits to bug reports/features | 5 | 5 |
| - Presentation/Demo to the Product Owner | 4 | 4 |