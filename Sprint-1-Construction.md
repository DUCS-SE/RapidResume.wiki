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
* * [Acceptance Plan](#AP)<br>
* * [Unit Testing Guidelines](#UTG)<br>
* * [Integration Plan](#IP)<br>
* * [Security Test Plan](#STP)<br>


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

<a name="analysis"></a>
## Analysis
<a name="SD"></a>
### Sequence Diagram
![](assets/rapid_resume_sequence_diagram.png)
<a name="AD"></a>
### Action Diagram
Scrape content and re-upload

![](assets/rapid_resume_scraping_activity.png)

Developer account hacked

![](assets/rapid_resume_hack_activity.png)

Click fraud

![](assets/rapid_resume_ad_activity.png)
<a name="design"></a>
## Design
<a name="ClassDiagram"></a>
### Class Diagram
![](assets/rapid_resume_class_diagram.png)
<a name="DevelopmentModel"></a>
### Development Model
![](assets/rapid_resume_development_model.png)
<a name="UI"></a>
### UI
![](assets/rapid_resume_UI_design.png)
<a name="DB"></a>
### Database Model
We determined that designing a database would introduce unnecessary scope to the project. Instead it will use a json object matched to a pdf. In the json object is an array with two pieces, the first with all the values for the different objects and what is copied. The second is all the coordinates for the object as mapped to the pdf in order to track location presses. The name of the pdf matches the json file name so that they are easily linked to one another.


`
[
    
    {

        "first_name":"Taylor",

        "last_name":"Sloan",

        "work_experience": [

            {

                "job1":"Quick Trip",

                "job1_title":"Cashier"

            },

            {

                "job2":"Walmart",

                "job2_title":"Cashier"

            }

        ]

    },

    {

        "first_name":"((50,120),(80,150))",

        "last_name":"((50,150),(80,180))",

        "work_experience": [

            {

                "job1":"((30,180),(80,210))",

                "job1_title":"((30,210),(80,240))"

            },

            {

                "job2":"((30,270),(80,300))",

                "job2_title":"((30,300),(80,330))"

            }

        ]

    }

]`
<a name="S1A"></a>
### Sprint 1 Architecture
![](assets/rapid_resume_construction_architecture.png)
<a name="IMPLEM"></a>
## Implementation
This sprint will be implemented through HTML/CSS/JavaScript. We will build extensions for the chrome browser with those languages and run some basic tests to ensure split screen is implementing in the way we desire it to. Plain HTML/CSS/JavaScript should be able to achieve this without the need for any extraneous packages.
<a name="test"></a>
## Testing
<a name="AP"></a>
### Acceptance Plan
Functionality Tested
After the completion of Sprint 1 the following functionality of the "View Resume" use case will be implemented:<br>
- A resizable window within the browser extension will display the resume content on one side and the job application site on the other.
- The windows within the browser will maintain an appropriate aspect ratio with respect to the current browser dimension.
Testing Methodology
An initial test will be conducted by the product manager to verify that the screen behaves as expected. Expected behavior is the page opening and closing upon clicking the extension button and resizing function working when dragging the bar. As stated before, the following sprints will implement more detail. As this sprint will be the scaffolding for the user interface, we will ensure that the screen maintains the proper ratio despite the dimensions.
<a name="UTG"></a>
### Unit Testing Guidelines
Testing guidelines will be focusing on largely UI and functionality. The primary purpose of Rapid Resume is ease of use, so user testing will be a focus with the project. However, user testing will be more of a focus in future sprints. For Sprint 1, the testing will include using the extension across multiple devices and OS's and ensuring the split screen view works.
<a name="IP"></a>
### Integration Plan
- Ensure all components, modules, and external services and libraries necessary for sprint.
- Ensure proper repositories for test results are accessible to the appropriate team members.
- Development team will produce a product that works for standard Chrome browsers initially. Functionality is required for all major OS's.
- Future testing will expand to other Chromium based browsers and Firefox.
<a name="STP"></a>
### Security Test Plan
As the extension is run almost entirely on a user's local computer without communication with outside networks security is a lesser concern than some other projects. With pretty much everything being client side there are fewer vulnerabilities. As a result the main vulnerabilities are click fraud, stolen developer credentials, and scraped code. To test the security of our program we will implement and test a function that reduces the amount of times a user can trigger an api call for the ad server, hopefully reducing the likelihood of someone exploiting it for click fraud. Additionally we want to make sure our API won't make the program vulnerable the other way around if Google were to be hacked or engage in ilicit actions. To do this we will connect to an example server we control and pentest our program through that controlled server. We will regularly check developer credentials to ensure they are secure, require 2FA, and regularly update passwords. This will be tested and enforced. As a way to ensure our code cannot be unknowingly manipulated or scraped we will ensure to obfuscate our code.