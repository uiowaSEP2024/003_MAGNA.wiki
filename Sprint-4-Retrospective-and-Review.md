### **Brief Review of Accomplishments**
- **Major UI/UX Improvements**: Introduced an intuitive design overhaul that enhanced user experience across the platform. This included streamlined navigation, optimized form layouts, and responsive elements that adjust to different screen sizes. 
- **Implementation of the Last Form - Travel Authorization**: Successfully developed and integrated the travel authorization form, completing our suite of required forms. This form supports complex logic for travel approvals, including dynamic fields based on destination and purpose.
- **Continuous Deployment**: Established a robust continuous deployment pipeline, ensuring that new changes are automatically and reliably deployed to the production environment after passing through the continuous integration checks.
- **Enhanced Testing**: Significantly increased the coverage and depth of our automated testing suite. This includes expanding both cucumber tests, which focus on end-to-end behavior-driven development, and pytest tests, which focus on more granular unit testing.

### **What Went Well**
- **Improved Burn Down Charts**: By including weekends and assigning points to bugs, we achieved a more accurate reflection of our sprint progress. This adjustment helped in better sprint planning and resource allocation.
- **Effective Bug Logging and Management**: Streamlined the process for logging and assigning bug issues, leading to quicker resolutions and a more stable platform.


### **What Went Wrong**
- **Slow Start Post-Spring Break**: The team experienced a delayed ramp-up in productivity following the spring break, impacting our sprint's momentum.
- **Delays in Pushing Smaller PRs**: A hesitation to merge smaller, incremental PRs led to bottlenecks in our development process.



### **Areas for Improvement**
- **Showcasing Cucumber Testing Evidence**: To ensure comprehensive user path coverage, we will explore tools or methods to better visualize and document our cucumber testing coverage. This could involve integrating with a tool that provides clear mappings between tests and user stories.
- **Refining PyTest and Coverage Settings**: Aim to adjust our pytest configurations and coverage settings to identify and close any gaps in our testing suite. This ensures that we maintain high-quality code across all features.
- **Enhanced Sprint Planning**: Introduce more rigorous sprint planning sessions to ensure that the team hits the ground running post-breaks or holidays. This includes pre-planning tasks and setting clear immediate goals for the first few days back.
- **Incremental PR Merges**: Foster a culture of integrating smaller PRs more frequently. This practice reduces integration conflicts and allows for faster feature testing and feedback.

## Burn Down Chart

<img width="544" alt="Screenshot 2024-03-31 at 9 31 04 PM" src="https://github.com/uiowaSEP2024/003_MAGNA/assets/69732849/299b41e8-d643-4dd5-aa4e-66eb950f3bbf">

## Metrics
_**Points Planned: 48**_

_**Points Completed: 36**_

_**Points Added: 5**_

_**Points Leftover: 17**_

_**PyTest Coverage: 86%**_

_**Cucumber Tests: 2284/2423 steps passed**_


## MVP Summary
* Currently the MVP is hosted on Heroku with a setup and seeded database. There are multiple working forms and admin specific features. User authentication is fully implemented.

## Problems encountered and their solutions
* Issue with continuous deployment to Heroku due to the pyproject.toml and poetry.lock not specifying a python version (i.e. "^3.7.11") when Heroku demanded a specific version of python (i.e. "3.8.1") for the push to not fail. The work around was to create a script that once pushed to main (and the continuous integration runs and passes) it will create a new temporary branch, change the python version, run the poetry lock, deploy to Heroku, and then delete itself.

* Small issue with a missing table on the Heroku deployment (django_sessions) which was do to incorrect migrations on the Heroku environment. The solution was to delete the temporary data on the deployment and rerun the migrations.

* We as a group did not have access to work over spring break and had a very slow start the first week back. Our solution was to sit down at the start of the next week and work together and get back on track.   

### **Goals for Sprint 5**
- **Comprehensive UX Testing**: Dedicate resources to ensure that every user interaction path is thoroughly tested, both manually and via automation. This includes not only functional tests but also usability testing to gather feedback on the new UI/UX improvements.
- **Implement Email Notifications**: Finalize and deploy the email notification system to enhance communication between users and managers upon form completion or updates. This improves the platform's interactivity and user engagement.
- **Midterm Planning**: With several team members facing midterms, strategically plan our workload to accommodate reduced availability. This might involve prioritizing tasks that require less collaboration or can be completed individually.
- **Client Expectation Management**: Prepare a detailed presentation for the client, outlining the project's current status, highlighting achievements, and setting realistic expectations for the remaining sprints. This includes a transparent discussion about the feasibility of their desired features within the project timeline.
- **Enhanced Collaboration and Communication**: Strengthen team communication and collaboration, particularly in the context of remote work and varied schedules. This could involve regular check-ins, more dynamic use of project management tools, and scheduled pair programming sessions.

