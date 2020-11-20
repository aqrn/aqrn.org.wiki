### Renewing Let's Encrypt SSL certificate 
The SSL certificate will automatically renew every 3 months via a `cron job` automatically created by [certbot](https://certbot.eff.org/lets-encrypt/ubuntufocal-nginx.html).

### TODO:
* Analyze server specs and assess whether there are security concerns we should be on top of / whether or not DigitalOcean will automatically update things like the `nginx` server and `gunicorn`
* Make following plan more specific to the project (i.e. use the repo [Issue](https://github.com/aqrn/aqrn.org/issues) feature?)

## Maintenance Plan

**Types of Maintenance: **Bugs corrections and version upgrades

**Corrective Process:**

1. End user submits a ticket to administrator. 

   a. Administrator categorizes ticket as bug or feature. 

     i. If ticket is categorized as bug, the ticket is submitted to the testing manager.
 
     ii. If ticket is categorized as feature, response is provided to end user. 

2. Ticket is categorized as bug and submitted to testing manager. 

3. Testing manager validates the categorization. 

    a. If categorized correctly, the ticket testing manager attempts to reproduce and investigate the issue.

      i. If the testing manager can reproduce the bug, the ticket is transferred to the development lead. 

      ii. If the bug cannot be reproduced, the ticket is returned to the reporter to request additional information. 

     b. If categorized incorrectly, the ticket is reexamined at step 1. 

4. Ticket is transferred to development lead where he/she assigns to a developer.

5. Developer provides high-level estimate to development leader and transfers item to development lead. 

6. Development lead approves or denies the ticket. 

     a. If approved, developer performs corrective items. 

     b. If not approved, item is closed and identified as deferred or will not fix. 

7. Once bug is fixed, change is deployed.



**Version Upgrades:**

1. aqrn Team identifies specifications on new features. Specifications will identify the requirements of the change and what the change should accomplish. 

2. aqrn Project Manger creates project plan, high-level designs, and low-level designs.

3. Once the requirements, high-level and low-level designs, and project plan are approved, aqrn development team writes the code. 

4. Once code is developed, the testing manager tests the code and identifies any corrective items. 

     a. If corrective items are identified, the development team corrects the code. 

     b. If no corrective items are identified, the project manager completes the deployment plan. 

5. Deployment plan is scheduled. 

6. aqrn software enters the continuous maintenance phase. 

