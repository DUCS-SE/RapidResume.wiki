# Rapid Resume - System Inception Model
The System Inception Model provides a high level view of the Rapid Resume Plugin. The model encompasses the initial requirements model, risk analysis, technology plan, security assessment, and architecture for the system.

### Rapid Resume - System Inception Model
## Table of Contents
- [Requirements Model](#requirements-model)
  - [Product Users](#product-users)
  - [Backlog](#backlog)
  - [Use Case Diagram](#use-case-diagram)
- [Technology Plan](#technology-plan)
- [Risk Analysis](#risk-analysis)
- [Effort Estimate](#effort-estimate)
  - [Nominal Effort Estimate](#nominal-effort-calculation)
  - [Effort Estimate](#effort-estimate-1)
- [Initial Architecture](#initial-architecture)

## Requirements Model
### Product Users
User | Description
--- | --- 
Job Applicants | An applicant is a person who uses the extension to apply for jobs.

## Backlog
Label | User Story
--- | --- 
Upload Resume | As a job applicant, I want to upload my resume so that it is convenient to access when applying for jobs.
Store Personal Data Safely | As a job applicant, I want to upload my resume to a local location so that my personal information is not taken by a company.
View Resume | As a job applicant, I want to be able to view all the versions of all of my resumes in the way that works best for me.
Multiple Resume | As a job applicant, I want to store multiple resume versions so I can easily apply for multiple types of jobs.
Switch Formats | As a job applicant, I want there to be a couple different ways to format my resume objects so that I can choose a layout that caters to the platform I am applying to.
Interact Easily | As a job applicant, I want to be able to easily interact with the platform so that I can focus on applying for jobs and not on using an application.
Manual Parsing | As a job applicant, I want to be able to manually parse my resume so the automated system doesn't mess it up.
Edit Page | As a job applicant, I want a window where I can edit my resume, upload a new one, and parse my resume all in one place.

## Use Case Diagram
The following diagram provides a graphical depiction of the ODHkr App requirement model. Functional requirements are represented using a white background, non-functional requirements are represented using a purple background, and security requirements are represented using a golden background.

![](assets/rapid_resume_use_case_diagram3.png)

## Technology Plan
Technology | Experience Rating
--- | --- 
**_Web Development_**
HTML/CSS/JavaScript | Extensive
React | Small Scale
Bootstrap | Small Scale
Webpack | None
Parcel | None
**_Ads and Hosting_**
Chrome Developer Dashboard | None
Google Analytics 4 | Moderate
Google Tag Manager | Moderate
Google Ads | Tutorial

### Experience Rating Scale
Rating Value | Description
--- | --- 
None | No experience using the technology.
Tutorial | Have worked through tutorials on the technology or have used the technology in a class
Small Scale | Have completed a project for a class using the technology or completed a small program on your own to learn the technology.
Moderate | Have used the technology in more that one class or have used in some job.
Extensive | Have used the technology extensively on a job.

## Risk Analysis
The Risk analysis that follows is based upon the analysis on the following page. [Risk Analysis Worksheet](https://github.com/DUCS-SE/RapidResume/wiki/Risk-Analysis-Worksheet)

### Technical Risk Severity
ID | Technical Risk | Bus-Rev | Bus-Mkt | Bus-Val | Bus-Rep
--- | --- | --- | --- | --- | ---
Tech-R-1 | Limited experience developing Chrome Extension | - | M | H | H |
Tech-R-2 | No experience making PDF viewable through HTML | - | - | H | H |
Tech-R-3 | No experience writing parsing algorithms | - | - | H | H |
Tech-R-4 | Inadequate testing does not cover requirements | - | - | H | H |
Tech-R-5 | Time for developers to work on project due to academic demands | M | L | H | H |
Tech-R-6 | Tools needed to develop an extension unfamiliar (Bootstrap, Webpack, Parcel) | M | L | H | H |
Tech-R-7 | Limited experience with Google Ads and no experience with implementing into a Chrome Extension | M | - | - | - |

### Business Goals
ID | Business Goal | Description
--- | --- | ---
Bus-Rev | Generate revenue through advertisements | Non-intrusive advertisements, like banner ads along the bottom of the extension, will be used to generate revenue for DUCS
Bus-Mkt | Create a market among job applicants for Rapid Resume | Through minimal advertisements, mostly focusing on word of mouth and social media usage, grow a market for Rapid Resume among job applicants of all levels and experience. It should also work across different cultures and countries by having a large number of translations. The actual text of the program is minimal, so few words would actually have to be translated while reaching a drastically larger audience.
Bus-Val | Create a tool that job applicants will value in their application process | Create a product that achieves the goal of providing value for its users by increasing efficiency and being user friendly
Bus-Rep | Improve the reputation of DUCS | Create a valuable tool that will demonstrate commitment to quality in order to improve the reputation of DUCS

### Risk Mitigation Plan
ID | Risk | Mitigation
--- | --- | ---
Tech-R-1 | Limited experience developing Chrome Extension | Schedule for and work through online tutorials
Tech-R-2 | No experience making PDF viewable through HTML | Search for tutorials on viewing PDFs through HTML
Tech-R-3 | No experience writing parsing algorithms | Schedule for and work through online tutorials
Tech-R-4 | Inadequate testing does not cover requirements | Utilize automated testing tools. Make testing a priority
Tech-R-5 | Time for developers to work on project due to academic demands | Allocate specific times to meet and work on the project. Delegate work according to team members' skills. Prioritize features to cut them down to an achievable list
Tech-R-6 | Tools needed to develop an extension unfamiliar (Bootstrap, Webpack, Parcel) | Schedule for and work through online tutorials
Tech-R-7 | Limited experience with Google Ads and no experience with implementing into a Chrome Extension | Schedule for and work through online tutorials

## Effort Estimate
### Nominal Effort Estimate
Screen/Report | Complexity | Obj Points | Notes
--- | --- | --- | ---
PDF viewer | Medium | 5 | Screen will be constructed by viewing resume with clickable components to copy
Object viewer | Simple | 1 | Screen will be constructed by showing object hierarchy with clickable leaf nodes to copy
Edit/tag viewer | Medium | 7 | Screen  will be constructed by showing resume with ability to highlight and save as object. Then can organize hierarchy
**Screens** | | **13** | 
Choose doc/profile | Simple | 2 | Select doc/profile from user own file system and save to program
Drop down field options | Hard | 20 | Parse the page content and recognize fields as different categories. Recommend fill categories from resume and objects
**Smaller widgets** | | **22** | 
Autofill | Hard | 20 | Parse the page content and recognize fields as different categories. Automatically fill categories from resume and objects
**Functions** | | **20** | 
**_Total Object Points_** | | _**55**_ | _**Total object points for the project**_
## Effort Estimate
Assumptions
* Productivity (PROD)
* * PROD estimate is 7
* * Justification: As we are students and unfamiliar with the process of actually coding a software, we estimate our productivity to be on the lower end as we anticipate increased learning curves in accordance with our experience
* No code reuse is anticipated so Adjusted Effort = Nominal Effort (NOP) = 55
* Effort estimate in person months (PM)
* * Effort(PM) = 55/7 = 7.85 person months
* Effort in calendar schedule
* * Max @ 2 hours per week
* * Taylor @ 5 hours per week
* * Ben @ 2 hours per week
* * 36 hours (9*4) per month on the project
* * 30.5 months - (140 hours per person month * 7.85 person months) / 36 hours per month

## Initial Architecture
![](assets/rapid_resume_initial_architecture.png)