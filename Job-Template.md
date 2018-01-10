Job Templates provide a convenient way to streamline the setup of Path Jobs.

# Creating a Template
1) Create a Job and configure it as you normally would.  
2) Select the Job node in the tree and right click to display the context menu.  Select the menu item to 'Export Template'
3) The template configuration dialog is shown.  Select which items you want included in the template.
4) Click OK and save the template.  The template name must follow the pattern of job_<some name>.json  When shown in the selection combobox, the job_ prefix and extension will not be shown.  To be accessible to Path, the templates should be saved into your Macro directory or Path Directory as configured in Path Preferences.

# What Can be Saved in a Template
## Post Processing 
* the post processor selection
* Post Processor arguments
* Output file name
## Stock 
* the Extent (optionally) 
* the Placement of the stock material (optionally)
## Setup Sheet 
options for include all or part of the [[SetupSheet]]
* Operation Heights
* Operation Depths
* Tool Rapid Speeds
** Tools
select individual tool controllers.
