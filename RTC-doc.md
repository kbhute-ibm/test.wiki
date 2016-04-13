# Indexes
* Currency work

# RTC ticket creation

#### To create RTC task under **Currency work** user story, below are the steps:

* Go to Project Dashboards -> LOZ_CM -> Current Plans widget and click on \<current sprint>. You will get the list of work items (user stories, tasks, etc) per owner.
* Go to Currency work user story (currently assigned to Koumudini Bhute)
* Select 'Create child work item' from the drop down at left-> Task -> <package_name - version> 
  For example, **cAdvisor - 0.20.2**
  - Add necessary details like Owned by, Planned for, Priority, Estimate, Time Remaining, Due Date, etc.
  - This task should ideally be owned by yourself.
  -  Please refer a screenshot [here](https://svn.persistent.co.in/svn/Opensource_Ecosystem_for_POWER/LoZ/docs/rtc_currency_work_snippet.png).

* Once above task is created, add 6 sub tasks under this task following same procedure as above:
  1. **Analysis of changes required for latest stable version**
     - Add necessary details like Owned by, Planned for, Priority, Estimate, Time Remaining, Due Date, etc. 
     - This task should ideally be owned by yourself.
     - Add Description to this ticket if any.
  2. **Update recipe**
     - Add necessary details like Owned by, Planned for, Priority, Estimate, Time Remaining, Due Date, etc. 
     - This task should ideally be owned by yourself.
     - Recipe should be uploaded on SVN.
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



