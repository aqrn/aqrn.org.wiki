### TODO:
* Analyze server specs and assess whether there are security concerns we should be on top of / whether or not DigitalOcean will automatically update things like the `nginx` server and `gunicorn`


## Maintenance Plan
### Perfective
**Specific Feature Ideas**
* Add ability to input cities (in addition to zip codes)
* Generate reports of cities' air quality data over a specified amount of time

**Feature Requests**
1. End user submits a bug under [Issues](https://github.com/aqrn/aqrn.org/issues) in the Github repository, using the "Feature request" template.
2. Ticket is transferred to development lead where he/she assigns to a developer.

3. Developer provides high-level estimate for feature to development leader and transfers item to development lead. 

4. Development lead approves or denies the ticket. 

     a. If approved, developer creates feature, following all steps of the development life cycle. 

     b. If not approved, item is closed and identified as "deferred" or "will not implement". 

5. Once feature is developed, change is deployed.

**Version Upgrades**

1. aqrn Team identifies specifications on new features. Specifications will identify the requirements of the change and what the change should accomplish. 

2. aqrn Project Manager creates project plan, high-level designs, and low-level designs.

3. Once the requirements, high-level and low-level designs, and project plan are approved, aqrn development team writes the code. 

4. Once code is developed, the testing manager tests the code and identifies any corrective items. 

     a. If corrective items are identified, the development team corrects the code. 

     b. If no corrective items are identified, the project manager completes the deployment plan. 

5. Deployment plan is scheduled. 

6. aqrn software enters the continuous maintenance phase. 

### Adaptive
* Check for updates to various aspects of the system every two to three months

**Renewing Let's Encrypt SSL certificate**

The SSL certificate will automatically renew every 3 months via a `cron job` automatically created by [certbot](https://certbot.eff.org/lets-encrypt/ubuntufocal-nginx.html).

### Corrective
**Reporting Bugs**
1. End user submits a bug under [Issues](https://github.com/aqrn/aqrn.org/issues) in the Github repository, using the "Report Bug" template.
2. Ticket is submitted to testing manager. 
3. Testing manager validates the categorization. 

    a. If categorized correctly, the ticket testing manager attempts to reproduce and investigate the issue.

      i. If the testing manager can reproduce the bug, the ticket is transferred to the development lead. 

      ii. If the bug cannot be reproduced, the ticket is returned to the reporter to request additional information. 

     b. If categorized incorrectly, the ticket is sent to the lead application developer as a feature. 
4. Ticket is transferred to development lead where he/she assigns to a developer.

5. Developer provides high-level estimate to development leader and transfers item to development lead. 

6. Development lead approves or denies the ticket. 

     a. If approved, developer performs corrective items. 

     b. If not approved, item is closed and identified as deferred or will not fix. 

7. Once bug is fixed, change is deployed.

### Preventive
* Review code, particularly when adding new features, to make sure it is clear
