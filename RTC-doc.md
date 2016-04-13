# RTC ticket creation

#### To create RTC task under **Currency work** user story, below are the steps:

* Go to Project Dashboards -> Loz_CM -> Current Plans widget and click on <intended sprint>. You will get the list of work items (user stories, tasks, etc) per owner.
* Go to Currency work user story (currently assigned to Koumudini Bhute)
* Select 'Create child work item' -> Task -> <package_name - version> 
  For example, cAdvisor - 0.20.2
  - Add necessary details like Owned by, Planned for, Priority, Estimate, Time Remaining, Due Date, etc.
  - This task should ideally be owned by yourself.

* Once above task is created, add 6 sub tasks under this task following same procedure as above:
  1. **Analysis of changes required for latest stable version**
     - Add necessary details like Owned by, Planned for, Priority, Estimate, Time Remaining, Due Date, etc. 
     - This task should ideally be owned by yourself.
     - Add Description to this ticket if any.
  2. **Update recipe**
     - Add necessary details like Owned by, Planned for, Priority, Estimate, Time Remaining, Due Date, etc. 
     - This task should ideally be owned by yourself.
  3. **Update Jenkins jobs**
     - Add necessary details like Owned by, Planned for, Priority, Estimate, Time Remaining, Due Date, etc. 
     - This task should ideally be owned by yourself.
  4. **Write Dockerfile**
     - Add necessary details like Owned by, Planned for, Priority, Estimate, Time Remaining, Due Date, etc. 
     - This task should ideally be owned by yourself.
  5. **Technical Review**
     - This task should ideally be owned by someone else.
     - Assign this task to someone if and only if above 4 tasks are completed.
  6. **Formatting review**
     - This task should ideally be owned by Amod or Shahid.
     - Make sure that before assigning this task to any of them, your all above jobs are marked as completed.

Once all 6 sub tasks are completed, you can mark the main sub task as completed. Please refer a screenshot [here](https://svn.persistent.co.in/svn/Opensource_Ecosystem_for_POWER/LoZ/docs/rtc_currency_work_snippet.png).



