# Rapid Resume Sprint 1 Construction Model
Sprint 1 focuses on creating the basic framework for the extension. By the end of the sprint we should have an extension that allows us to split the screen in two pieces and fill the extension with custom content. The size should be variable as dependent on a dragged bar. This page presents the Construction Model for the sprint.

* [Requirements](#requirements)<br>
* * [Backlog](#backlog)<br>
* * [Use Case Model](#ucm)<br>
* * [Actor Details](#actorDetails)<br>
* [Analysis](#analysis)<br>
* * [Sequence Diagrams](#SD)<br>
* * [Action Diagrams](#AD)<br>
* [Design](#design)<br>
* * [Class Diagram](#ClassDiagram)<br>
* * [Development Model](#DevelopmentModel)<br>
* * [UI](#UI)<br>
* * [Database Model](#DB)<br>
* * [Sprint 1 Architecture](#S1A)<br>
* [Implementation](#IMPLEM)<br>
* [Testing](#test)<br>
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

## Analysis
### Sequence Diagram
![](assets/rapid_resume_sequence_diagram.png)
### Action Diagram
Scrape content and re-upload

![](assets/rapid_resume_scraping_activity.png)

Developer account hacked

![](assets/rapid_resume_hack_activity.png)

Click fraud

![](assets/rapid_resume_ad_activity.png)

## Design
### Class Diagram
HERE!!!
### Development Model
HERE!!!
### UI
![](assets/rapid_resume_UI_design.png)
### Database Model
HERE!!!
### Sprint 1 Architecture
HERE!!!

## Implementation
HERE!!!

## Testing
### Acceptance Plan
Functionality Tested
After the completion of Sprint 1 the following functionality of the "View Resume" use case will be implemented:<br>
- A resizable window within the browser extension will display the resume content on one side and the job application site on the other.
- The windows within the browser will maintain an appropriate aspect ratio with respect to the current browser dimension.
Testing Methodology
An initial test will be conducted by the product manager to verify that the screen behaves as expected. Expected behavior is the page opening and closing upon clicking the extension button and resizing function working when dragging the bar. As stated before, the following sprints will implement more detail. As this sprint will be the scaffolding for the user interface, we will ensure that the screen maintains the proper ratio despite the dimensions.
### Unit Testing Guidelines
HERE!!!
### Integration Plan
HERE!!!
### Security Test Plan
HERE!!!