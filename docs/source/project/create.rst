Project Creation
================

After you have created an Institution or joined an Institution with Admin privileges and loaded any desired imagery into your Institution, you are ready to create a new project.

Setting project goals
---------------------

Before starting a data collection effort in CEO, make sure you have concrete goals, indicators, and metrics for your initiative. While this manual focuses on technical issues, other resources are available to help you create these goals, indicators, and metrics. Some helpful resources include:

- The *Road to Restoration: A Guide to Identifying Priorities and Indicators for Monitoring Forest and Landscape Restoration*, found at: http://www.fao.org/in-action/forest-landscape-restoration-mechanism/resources/detail/en/c/1253837/. This guide from FAO & WRI outlines steps toward setting goals, choosing indicators, and defining metrics.

If your project is focused on land use or land cover classification, you also need to have a classification scheme and an interpretation key. A classification scheme should be exhaustive, exclusive, consistent with the purpose of the work, and sufficiently descriptive. The scheme can be either single level or hierarchical and it does not need to be of uniform detail. Data collectors refer to an interpretation key—a collection of rules, imagery, and guidance—to classify land cover elements. A comprehensive interpretation key allows data collectors to produce more consistent and reliable results.

-  Chapters 2 & 3 of the Theoretical Manual from Collect Earth Online, found at https://www.collect.earth/wp-content/uploads/2022/11/CEO_Theoretical_Manual.pdf.

Designing a project is an iterative process, and you will probably need to make multiple edits to projects in CEO as you refine your goals, land use or land cover classification schemes, imagery sources, etc. These changes can be made to a project before your project is published. This means that you can create a project and collect test data in it, and edit any errors you find before publishing the project.

Some things can also be changed after a project is published, including imagery. For example, if you realize after you have created a project that you have forgotten to add an imagery layer, you can add it after project setup.

The survey questions that are asked about each survey point cannot currently be changed after the project is published. Do not start data collection until you are sure that your survey questions are correct.

The instructions below assume you are starting on your **Institution** page and are logged in as an Administrator for your Institution.

The Create Project Wizard
-------------------------

In the **Projects** tab on your Institution page, click **[Add New Project]**. This will bring you to the Create Project wizard. This option is only available if you are an Adminstrator of an Institution. 

.. figure:: ../_images/project1.png
    :alt: Create New Project button
    :align: center
    :width: 50%

.. TODO: Replace image of "Create new project" button

The first step is to determine the **Project Setup**. You have three options:
1. Create new project. 
2. Select from an existing template
3. Import Collect Earth Project

.. TODO: Add image of Project Setup

Create new project
------------------

This allows you to create a project entirely from scratch. The wizard comprises 8 parts: Project Overview, Imagery Selection, Project Boundary, Plot Generation, Sample Design, Survey Questions, Survey Rules, and finally Review Project. 

You can navigate between the different parts of the wizard using the progress bar at the top of the page or the **[Continue]** and **[Back]** buttons at the bottom of the page. You can also click **[Save Draft]** to save your progress and return to the wizard later. The **[Exit]** button will take you back to your Institution page without saving any changes you have made in the wizard. 

Each of these parts are described in detail in the following sections.

.. figure:: ../_images/project2.png
    :alt: The Project Wizard
    :align: center
    :width: 70%

.. TODO: Replace image of all of the steps
.. Note: removed image project2-1.png when updating documentation for the new UI 

.. _templates:

Use a Project Template (Optional)
---------------------------------

This feature is used to copy all the information—including project info, area, and sampling design—from an existing published project to a new project. This is useful if you have an existing project you want to duplicate for another year or location, or if you are iterating through project design. For a template, you may use any available published or closed project from your institution. You cannot use deleted projects. You cannot use another institution’s private project but you can use another institution’s public project (any website visitor or CEO user). For more on project privacy settings, see **Visibility**.

- Click on the **Show Public Projects** checkbox if you would like to view all public projects in CEO that you can use as a template. If you do not check this box, you will only see your institution’s projects.

  .. figure:: ../_images/project3.png
     :alt: Public projects
     :align: center
     :width: 50%
.. TODO: Replace image

- **Template Filter (Name or ID)**: To filter the projects, type in a keyword in an existing project’s name or the Project ID Number. You can find the Project ID number by navigating to the project you want to copy and looking at the URL.

  .. figure:: ../_images/project4.png
      :alt: Find the project ID
      :align: center
      :width: 50%
.. TODO: Replace image

- Then click on the dropdown menu under **Select Template Project** and click on the project’s name.

  .. figure:: ../_images/project5.png
      :alt: Select Prject
      :align: center
      :width: 70%
.. TODO: Replace image

- When you find the project that you would like to use as a template, click on the project name, then click **Select** to load the template information.

 .. note::

    If you select a project under **Select Template**, and then if you clear the project selection the Imagery Preview in the next section may display only gray/white. Change the **Default Imagery** to any other source and then back to the source you are interested in and the basemap will reappear.

- Loading a template will create two checkboxes under the Project Overview step:
  - If **Use template plot design** is checked, the Plot Generation section will only display an overview of the number of plots, etc. Uncheck this box to change those parameters.
  - **Use template widgets** refers to Geo-Dash options covered in :doc:`geodash`.

Import Collect Earth Project (Optional)
---------------------------------------

You can also import an existing Collect Earth desktop project. This is useful if you have a project that was created in the desktop version of Collect Earth and you want to import it into CEO. This will open a new window where you can upload your existing project file. The file should be a .cep file, which is the format used by Collect Earth. Once you have selected the file, click **[Upload]** to upload it to CEO. CEO will then import the project and create a new project in your institution with the same name and description as the original project. You can then edit the project as needed.

.. figure:: ../_images/project5-1.png
   :alt: Import Collect Earth Project option in the project wizard.
   :align: center
   :width: 50%

.. TODO: Replace image

