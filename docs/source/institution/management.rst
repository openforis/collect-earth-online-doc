Institution management
======================

Institution information
-----------------------

If you are an Administrator for an Institution, you can make changes to your Institution's information after the Institution is created.

1. If you want to make changes, start by navigating to your Institution’s info page (See :doc:`create`).
2. You can make changes to the Institution page by clicking **[Edit]** at the top of the page.
3. You can also view the Institution's Dashboard or delete your Institution by clicking **[Delete]**. 
   
   .. warning::
    
     Deleting an Institution is **PERMANENT**, and your Institution cannot be recovered afterwards. **ALL PROJECTS ASSOCIATED WITH THE INSTITUTION WILL ALSO BE DELETED.**

Key Institution components
--------------------------

More importantly, you can also manage three aspects of your Institution that allow data collection through CEO. These include the **Imagery** available, the data collection **Projects**, and the **Users** associated with the Institution. This information is displayed in three panels on the left of your **Institution’s** info page.

1. The **Projects** panel lists your Institution's projects, identifies projects as public or private, and allows you to create new projects. This is discussed in more detail in :doc:`../project/create`.
2. The **Imagery** tab lists all available imagery. You can add new imagery feeds here as well. For more detail, see :doc:`imagery`.
3. The **Users** panel lists your Institution's members and allows them to be updated. This is discussed below.

Project management
------------------

As an Administrator, you can manage the projects associated with your Institution in the **Projects** tab of your Institution page. You can create new projects, edit existing projects, and delete projects. You can also download plot, sample, and shapefile data for your Institution's projects.

.. figure:: ../_images/institution3.png
   :alt: Options in the Projects tab of an Institution.
   :align: center
   :width: 50%
.. TODO: Replace image, showing add new project button, change visibility, and top of the table
You can create a new project by clicking the **[Add New Project]** button. This will take you to the **Create Project** page, where you can specify the project name, description, and other details. You can also select the imagery and WMS feeds that will be used in the project. For more detail on setting up a project, see :doc:`../project/create`.

Below this, you can see three options for managing your Institution's projects.  

1. **[Change Project Visibility]**: This allows you to change the visibility of your Institution's projects. There are four different levels of visibility: Public, Users, Institution, and Private. Public projects are visible to all users with or without a CEO account, Users projects are visible to any user logged in with a CEO account, Institution projects are only visible to members or administrators of the Institution, and Private projects are only visible to the Institutions Administrators.

.. figure:: ../_images/institution4.png
   :alt: Changing project visibility.
   :align: center
   :width: 50%

1. **[Delete]**: This allows you to delete selected projects from your Institution. You can select multiple projects by checking the boxes next to their names. Once you have selected the projects you want to delete, click the **[Delete Selected]** button. CEO will ask you to confirm your changes. Click **[OK]** to confirm. **PROJECT DELETION IS PERMANENT** and cannot be undone. All data collected in the project will also be deleted, including plots, samples, and answers.
2. **[Download]**: This allows you to download the data from multiple projects. You can download the data in three formats: Plot Data, Sample Data, and Shapefile. The Plot Data and Sample Data include all the data collected for each project, and the Shapefile includes the spatial data for each project. Click on the button for each of the format(s) you want to download, and CEO will generate a compressed file for you to download. For more information on downloading data, see :doc:`../project/management`.

.. figure:: ../_images/institution5.png
   :alt: Bulk download options.
   :align: center
   :width: 50%

In addition to these options, there are individual options for each project in the list. You may sort the table by clicking on the headers, or use the search bar at the top to find a project by name:

1. **[Selection Checkbox]**: This allows you to select a project for bulk actions, such as deleting or downloading data.
2. **[Project Visibility Level]**: This indicates the visibility level of the project. The visibility levels are Public, Users, Institution, and Private. You can change the visibility level of a project using the bulk action menu above or in the Project's Management page.
3. **[Project Name]**: This is the name of the project. Clicking on the project name will take you to the project's data collection page, where you can collect data for the project.
4. **[Date Created]**: The date the project was created
5. **[Total Plots]**: The total number of plots for the project. Note: Simplified Projects will always show "1" here. 
6. **[Completion %]**: The percentage of the plots that have been answered. 
7. **[Publication]**: If the project is published or unpublished
8. **[Edit]**: This allows you to edit the project details, including the project name, description, and imagery. You can also change the visibility of the project from this page.
9. **[Collect]**: This allows you to go directly to the data collection page

.. figure:: ../_images/institution6.png
   :alt: Project management options.
   :align: center
   :width: 50%
.. TODO: replace this with an image - maybe of the full table? 
Imagery management
------------------

As an Administrator, you can manage the imagery available for your Institution in the **Imagery** tab of your Institution page. You can add new imagery feeds, edit existing imagery feeds, and delete imagery feeds.

At the top of the **Imagery** tab is the **[+ Add New Imagery]** button. This allows you to add a new imagery feed to your Institution. Clicking this button will open the **Add Imagery** interface, where you can specify the imagery feed details. For more information on adding imagery, see :doc:`imagery`.

At the top of the page are bulk actions for managing imagery feeds:

1. **[Change Imagery Visibility]**: This allows you to change the visibility of your Institution's imagery feeds. There are two levels of visibility: Public Institution Imagery and Private Institution Imagery. Private Institution imagery feeds are only available to the Institution that created them, even if used for a project open to all CEO users. Public Instituion Imagery feeds are available to anyone collecting data for your project. **USE THIS AT YOUR OWN RISK** If your project is public, the imagery is visible to all users. You can change the visibility of an imagery feed by selecting it from the list and clicking the **[Change Visibility]** button. CEO will ask you to confirm your changes. Click **[OK]** to confirm. 
2. **[Delete Selected]**: This allows you to delete selected imagery feeds from your Institution. You can select multiple imagery feeds by checking the boxes next to their names. Once you have selected the imagery feeds you want to delete, click the **[Delete Selected]** button. CEO will ask you to confirm your changes. Click **[OK]** to confirm. **IMAGERY DELETION IS PERMANENT** and cannot be undone.

Next to each imagery feed in the list are individual options for managing that feed:

1. **[Selection Checkbox]**: This allows you to select an imagery feed for bulk actions, such as changing visibility or deleting.
2. **[Title]**: This is the name of the imagery feed.
3. **[Created Date]**: This is the date the imagery was added to the Institution
4. **[Actions]**: This allows you to edit the imagery feed details.

.. figure:: ../_images/institution7.png
   :alt: Imagery management options.
   :align: center
   :width: 50%
.. TODO: 

Institution user (member) management
------------------------------------

As an Administrator, you can add a Collect Earth Online user to the Institution by clicking the **[Add User]** button and typing the user's email into the Email Address box. To add more than one user click **[Add User]**. You can adjust the role of each individual new user to be either an Admin or a Member. 

.. tip::
   
   Only email addresses that have already created a CEO account can be added to the Institution.

.. TODO: Add image of the new "Add User" dialogue

There are two roles for users in an Institution: **Admin** and **Member**. The Administrator role allows the user to edit any of the Institution's projects, add and delete imagery, and manage the Institution's Users. The Member role allows the user to collect data in the Institution's projects.

As an Administrator, you can change the role of any user using the **[Change Role]** option:

1. Select a user via the Selection Checkbox next to their email. You may select more than one user. 
2. Click the **[Change Role]** button and select **Admin** or **Member**.
3. The Role for all selected users will automatically update. Users will receive an email that their Role has been updated. 
4. You can also remove users from the Institution by clicking on the **[Delete]** button. If you do this, the user will no longer be able to access any of the Institution's projects.  

You can approve or reject pending affiliation requests as well.

1. If a user has requested to join your Institution, you will see their email address in the list of users with a status of "**Pending**." 
2. Administrators of the Institution will receive an email notification that a user has requested to join. 
3. You can approve this request by clicking the box next to their email and changing their role to **Admin** or **Member**. If you select **Admin**, the user will be given Administrator privileges for the Institution. If you select **Member**, the user will be given member privileges.
4. You can deny this request by clicking the **[Delete]** button. This will remove the user from the list of pending requests. 

   .. note::
   
      If you are an Administrator for an Institution, you can also remove other Administrators from the Institution. However, you cannot remove yourself from the Institution. If you want to remove yourself from the Institution, you will need to ask another Administrator to do this for you.

   .. note::
      
      To restrict the Administrator capabilities of a user to only one of the Institution's projects, you can create a new Institution specifically for that project. Add the user as an Administrator for the new Institution.


Other Administrator privileges
------------------------------

1. As an Administrator, you can review and modify the answers for all plots, including plots labeled by other CEO users. Members of an Institution can only review and modify answers for plots they themselves have labeled. To access this feature, use the **Admin Review** toggle for the **Navigate Through** dropdown menu on the **Collection Page**. See :doc:`../project/reviewdata` for more information.
2. As an Administrator you can review Draft Mode projects that you or other Administrators have created. This is discussed further in :doc:`../project/create`.
3. As an Administrator, you can download collected data from Institution projects. See :doc:`../project/reviewproject`.
4. Administrators can view statistics for individual users. On the Users tab, click **[View User Stats]**. This will open a modal to see the total projects, average analysis duration, and specific user stats for total plots and speed by project. 
.. TODO: Add image of the User Stats modal? 
