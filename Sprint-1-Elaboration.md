# Rapid Resume Sprint 1 Elaboration Model
Sprint 1 focuses on creating the basic framework for the extension. By the end of the sprint we should have an extension that allows us to split the screen in two pieces and fill the extension with custom content. The size should be variable as dependent on a dragged bar. This page presents the Elaboration Model for the sprint. This page presents the Elaboration Model for the sprint.

* [Requirements](#requirements)<br>
* * [Backlog](#backlog)<br>
* * [Use Case Model](#ucm)<br>
* * [Actor Details](#actorDetails)<br>
* [Requirement Analysis](#requirement_analysis)<br>
* [Design](#design)<br>
* * [Elaboration Class Diagram](#ElabDiag)<br>
* * [Elaboration Architecture](#ElabArch)<br>
* [Abuse Cases](#abuseCase)<br>
* [Abuse Case Analysis](#abuseCaseAnalysis)<br>
* [Acceptance Plan](#aplan)

<a name="requirements"></a>
## Requirements
<a name="backlog"></a>
### Backlog
Label | User Story
--- | ---
View Resume | As a job applicant, I want to be able to view the extension contents next to the rest of the page content.

<a name="ucm"></a>
### Use Case Model
![](assets/rapid_resume_sprint_1.png)
<a name="actorDetails"></a>
### Actor Details
User | Description
--- | --- 
Job Applicants | An applicant is a person who uses the extension to apply for jobs.

<a name="requirement_analysis"></a>
## Requirements Analysis
View Resume Story
***
For sprint 1 the primary focus is creating a way to view a window that will hold the rest of extension contents. Functionality and more paths will be added in later sprints.
***
![](assets/Screenshot_20240419_011826.png)
Hand drawn. Will be implemented in Gliffy later.
<a name="design"></a>
## Design
<a name="ElabDiag"></a>
### Elaboration Class Diagram
![](assets/rapid_resume_elaboration_class_diagram.png)
<a name="ElabArch"></a>
### Elaboration Architecture
![](assets/rapid_resume_elaboration_architecture.png)

<a name="abuseCase"></a>
## Abuse Cases
Label | Abuse case story
--- | ---
Scrape content and re-upload | As a content scraper, I want to scrape the code that creates Rapid Resume from the released extension then upload my own maliciously modified version masquerading as the proper DUCS extension.
Developer account hacked | As a hacker I want to break into and log in to a developer account and push an update to the extension containing malicious code.
Click fraud | As a malicious competitor I may attempt click fraud with the extensions's advertisements as a way to get the company banned from the ad servers.

<a name="abuseCaseAnalysis"></a>
## Abuse Case Analysis
### Scrape content and re-upload
![](assets/rapid_resume_scraping_activity.png)
### Developer account hacked
![](assets/rapid_resume_hack_activity.png)
### Click fraud
![](assets/rapid_resume_ad_activity.png)

<a name="aplan"></a>
## Sprint 1 Acceptance Plan
### Functionality Tested

After the completion of Sprint 1 the following functionality of the "View Resume" use case will be implemented:<br>
- A resizable window within the browser extension will display the resume content on one side and the job application site on the other.
- The windows within the browser will maintain an appropriate aspect ratio with respect to the current browser dimension.

### Testing Methodology
An initial test will be conducted by the product manager to verify that the screen behaves as expected. Expected behavior is the page opening and closing upon clicking the extension button and resizing function working when dragging the bar. As stated before, the following sprints will implement more detail. As this sprint will be the scaffolding for the user interface, we will ensure that the screen maintains the proper ratio despite the dimensions.