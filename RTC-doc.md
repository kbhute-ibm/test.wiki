# Indexes
* Currency work process
* RTC ticket creation for Currency work

# Currency work process
  * Currency work is the task where you need to build and verify a package on Linux on z System. The recipe is present on [IBM community](https://www.ibm.com/developerworks/community/forums/html/topic?id=5dee144a-7c64-4bfe-884f-751d6308dbdf) for older version. You need to refer it for the given latest stable version.  
  * Below are good practices while working under Currency Work:  
    - Whenever you get a particular package to build from source, check Jenkins Status sheet [here](http://kportal.persistent.co.in/sites/IBMC/OEPower/Project%20Specific%20Documents/SystemZ_tracking/Jenkins%20Jobs%20Status.xls).
    - Refer **Latest Stable Version** column of 'Community Packages' tab to know the latest stable version of the package. Also refer **Latest stable version – Reference links** column. The link will take you to the official website of that package. Check latest stable version before starting with it.
    - Many packages are already provided by default repositories of that distribution. For ex, MySQL-5.6 we have built from source for RHEL and SLES distributions, however it is already present on Ubuntu default repositories. If you get the package with latest version, then convey this to team and stop working on that.
    - If the package is not provided in default repositories, refer its recipe from [IBM community](https://www.ibm.com/developerworks/community/forums/html/topic?id=5dee144a-7c64-4bfe-884f-751d6308dbdf) page.
    - If extra changes are required for building latest version, add them in the recipe and commit it on SVN.
    - This recipe will later replace IBM community recipe.
    - Also add/update jenkins jobs and dockerfiles for the package which should point to latest version now.
    - Send the recipe for review to someone.

# RTC ticket creation

#### To create RTC task under **Currency work** user story, below are the steps:

* Go to Project Dashboards -> LOZ_CM -> Current Plans widget and click on \<current sprint>. You will get the list of work items (user stories, tasks, etc) per owner.
* Go to Currency work user story (currently assigned to Koumudini Bhute)
* Select 'Create child work item' from the drop down at left-> Task -> <package_name - version> 
  For example, **cAdvisor - 0.20.2**
  - Add necessary details like Owned by, Planned for, Priority, Estimate, Time Remaining, Due Date, etc.
  - This task should ideally be owned by yourself.
  -  Please refer a small snippet of ideal tickets structure [here](https://svn.persistent.co.in/svn/Opensource_Ecosystem_for_POWER/LoZ/docs/rtc_currency_work_snippet.png).

* Once above task is created, add 6 sub tasks under this task following same procedure as above:
  1. **Analysis of changes required for latest stable version**
     - Add necessary details like Owned by, Planned for, Priority, Estimate, Time Remaining, Due Date, etc. 
     - This task should ideally be owned by yourself.
     - Add Description to this ticket if any.
  2. **Update recipe**
     - Add necessary details like Owned by, Planned for, Priority, Estimate, Time Remaining, Due Date, etc. 
     - This task should ideally be owned by yourself.
     - Recipe should be uploaded on SVN. FORMAT??
  3. **Update Jenkins jobs**
     - Add necessary details like Owned by, Planned for, Priority, Estimate, Time Remaining, Due Date, etc. 
     - This task should ideally be owned by yourself.
     - You would need to add/update jenkins jobs for the package you are working on. To go to Jenkins Dashboard, click [here](http://ecos0017.pok.stglabs.ibm.com/jenkins/).
  4. **Write Dockerfile**
     - Add necessary details like Owned by, Planned for, Priority, Estimate, Time Remaining, Due Date, etc. 
     - This task should ideally be owned by yourself.
     - Dockerfiles should be written ONLY for RHEL7 and SLES12.
     - Dockerfiles should be updated on SVN with proper comments.
  5. **Technical Review**
     - This task should ideally be owned by someone else.
     - Assign this task to someone if and only if above 4 tasks are completed.
     - If there is any issue in the recipe then reassign this back to the owner
  6. **Formatting review**
     - This task should ideally be owned by Amod or Shahid.
     - Make sure that before assigning this task to any of them, your all above jobs are marked as completed.
     - **IMP:** This ticket MUST have following details in its Description field:
       -	Package: \<Name of Package>
       -	Version: \<Version of the package>
       -	Technical Review Ticket: \<Ticket number of Tech review if any>
       -	Published Version: \<Version Currently published>
       -	Owner: \<Person who has created this recipe>
       -	Changes: \<Modifications from the current published recipe>



Once all 6 sub tasks are completed, you can mark the main sub task as completed.

Modifications are to be continued.......



