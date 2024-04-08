# Rapid Resume Sprint 1 Inception Model
Sprint 1 focuses on creating the basic framework for the extension. By the end of the sprint we should have an extension that allows us to split the screen in two pieces and fill the extension with custom content. The size should be variable as dependent on a dragged bar. This page presents the Elaboration Model for the sprint. This page presents the Inception Model for the sprint.


## Rapid Resume - Sprint1 Inception Model
[Requirements](#requirements)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Backlog](#backlog)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Use Case Model](#ucm)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Actor Details](#actorDetails)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Abuse Cases](#abuseDetails)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Technology Plan](#technology)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Risk Analysis](#risk)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Architecture](#architecture)<br>

## Requirements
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

<a name="abuseDetails"></a>
### Abuse Cases
Label | Abuse case story
--- | ---
Scrape content and re-upload | As a content scraper, I want to scrape the code that creates Rapid Resume from the released extension then upload my own maliciously modified version masquerading as the proper DUCS extension.
Developer account hacked | As a hacker I want to break into and log in to a developer account and push an update to the extension containing malicious code.
Click fraud | As a malicious competitor I may attempt click fraud with the extensions's advertisements as a way to get the company banned from the ad servers.

<a name="technology"></a>
## Technology Plan
As the goal of the first sprint is to create a bare bones skeleton to house the rest of the project, there is not a large breadth of required technology. The following technologies will be employed in the sprint.
Technology | Experience Rating
--- | --- 
**_Web Development_**
HTML/CSS/JavaScript | Extensive

<a name="risk"></a>
## Risk Analysis
### Risk Mitigation Plan
Risk | Mitigation
--- | ---
Limited experience developing Chrome Extension | Schedule for and work through online tutorials
Inadequate testing does not cover requirements | Utilize automated testing tools. Make testing a priority
Time for developers to work on project due to academic demands | Allocate specific times to meet and work on the project. Delegate work according to team members' skills. Prioritize features to cut them down to an achievable list

<a name="architecture"></a>
## Architecture for Sprint 1
As the focus of Sprint 1 is to just create the artifact of the extension, there are not yet any extraneous connections.
![](assets/rapid_resume_sprint_1_architecture.png)