This page describes the organization of the files in the r33_dashboards repository. This information can be used to navigate and appropriately modify folders and files.

## Folder structure

-   **.quarto**: This folder contains automatically generated project-specific metadata and configuration files that need to persist from one render of the quarto website to another.

-   **_freeze**: This folder contains the computational results of documents executed with freeze. These are automatically generated.

-   **_site**: This folder contains the rendered HTML files for the Quarto website. These are automatically generated during renders.

-   **assets**: This folder contains code for custom CSS styling of the dashboards.

-   **data**: This folder contains data files (e.g., CSV, Rds).

    -   **aps_reports** - Contains cleaned APS reports data.

    -   **detect_tool** - Contains cleaned DETECT tool data, including link data.

    -   **detect_tool_pilot** - Contains raw and cleaned DETECT tool pilot data, including link data.

-   **data_management folder**

    -   **aps_reports** - Contains files for cleaning and transforming the APS reports data in preparation for visualization.

    -   **detect_tool** - Contains files for cleaning and transforming the DETECT tool data in preparation for visualization.

    -   **detect_tool_pilot** - Contains files for cleaning and transforming the DETECT tool pilot data in preparation for visualization.

    -   **mock_data** - Contains files for generating and preparing mock data for the clinician, recruitment and scheduling and screening tool mock dashboards.

-   **graphics**: This folder contains the graphics, such as the DETECT logo used in this project.

-   **r**: This folder contains R scripts. Typically, R scripts are only used for writing custom functions.

-   **sections**: This folder contains the code used to create each page/ section of the dashboard website.

## What do all the code files in this repository do?

In general, you won't be able to do much with the files in this repository without the DETECT-RPC data. So, if you haven't already, you will need to [download the DETECT data to your computer](https://github.com/brad-cannell/r33_dashboards/wiki/DETECT%E2%80%90RPC-Data). Below are descriptions for the purposes of each of the files in this repository:

-   **data_management folder**

    -   **aps_reports** 

        -   **data_01_aps_reports.qmd** - Cleans the APS reports dataset assessed through REDCap API and creates an RDS file containing the cleaned data.

        -   **variable_descriptions** - RDS file containing a data frame of the variable names and descriptions.

    -   **detect_tool**

        -   **data_01_detect_tool.qmd** - Cleans the DETECT-RPC tool dataset assessed through REDCap API and creates an RDS file containing the cleaned data.

        -   **data_02_detect_tool.qmd** - Further transforms the DETECT-RPC tool data in preparation for dashboard visualization.

        -   **variable_descriptions** - RDS file containing a data frame of the variable names and descriptions.

    -   **detect_tool_pilot**

        -   **data_01_detect_tool_pilot_test.qmd** - Cleans the DETECT-RPC tool pilot test dataset and creates an RDS file containing the cleaned data.

        -   **data_02_detect_tool_pilot_test.qmd** - Further transforms the DETECT-RPC tool pilot test data in preparation for dashboard visualization.

        -   **variable_descriptions** - RDS file containing a data frame of the variable names and descriptions.

    -   **mock_data**

        -   **01_mock_data_creation.qmd** - Code for generating mock data for the clinician, recruitment and scheduling and screening tool mock dashboards.
        
        -   **02_clinician_tracker_data_analysis.qmd** - Code for preparing the mock data for the clinician tracker mock dashboard.      

        -   **03_recruiter_scheduling_data_calc.qmd** - Code for preparing the recruitment and scheduling mock dashboard mock data. 

-   **r folder**

    -   **add_shade_column.R** – This file contains a function that adds a new column called `shade` to a data frame, which is always in the first position. The value of `shade` will alternate between TRUE and FALSE according to the value of the `var` column. It will be used to add a background to the DataTable with every other variable shaded.

    -   **add_shade_column_x_rows.R** – This file contains a function that adds a new column called `shade_col` to a data frame, which has already been ordered as desired in the final output. The new column is always in the first position, and it can be used to add a background to every other x number of rows in a DataTable. e.g., every other three rows or even every other 100 rows.

    -   **broad_check_message.R** - Function that generates a data file info message. 

    -   **color_alert.R** - Function that conditionally sets value box colors. 

    -   **cont_stats.R** – This file contains a function that creates statistical summary columns containing calculated values for n, mean, and 95% confidence interval; and median and 95% confidence interval for a numeric column using the `n_mean_ci` and `n_median_ci` functions.

    -   **cont_stats_grouped.R** - This file contains a function that creates statistical summary columns containing calculated values for N, mean and 95% confidence interval; and median and 95% confidence interval for a numeric column grouped by another column using the `n_mean_ci_grouped` and `n_median_ci_grouped` functions.

    -   **data_cleaning_tools.R** – This file contains functions used in the data management data cleaning files. These functions provide summaries of data variable values that help in the data-cleaning process.

    -   **fact_reloc.R** - This file contains a function that creates a new factor version of a column and then positions the new factor column directly behind the non-factor version of the column in the data frame. The new factor column will automatically use the `_f` naming convention. Internally, it uses a combination of `factor()` and `dplyr::relocate()`.
    
    -   **format_table.R** - This file contains a function that creates formatted flextables for the dashboard.
    
    -   **guage_chart.R** - This file contains a function for creating guage charts.

    -   **get_unique_value_summary.R** - This file contains a function that creates a summary table of unique values in target columns, with counts.

    -   **identify_codebook_variables_to_update.R** - The purpose of the function in this file is to compare the variables included in the last run of the codebook file to the variables in the last run of the data cleaning file so it's easier to determine which variables need to be included and which need to be removed from the codebook.
    
    -   **month_name_year.R** - The function in this file converts a POSIXCT date variable to month - year variable e.g. Jun 2023

    -   **missingness_pattern.R** - The function in this file creates a flextable showing missingness patterns for a data frame.

    -   **missingness_summary.R** - The function in this file creates a flextable showing a missingness summary of the number of missing and non-missing rows for each data frame variable specified.

    -   **n_mean_ci.R** - The function in this file creates statistical summary columns containing calculated values for N, mean, and 95% confidence interval for a numeric column.

    -   **n_mean_ci_grouped.R** - The function in this file creates statistical summary columns containing calculated values for N, mean, and 95% confidence interval for a numeric column grouped by another column.

    -   **n_median_ci.R** - The function in this file creates statistical summary columns containing calculated values for N, median, and 95% confidence interval for a numeric column.

    -   **n_median_ci_grouped.R** - The function in this file creates statistical summary columns containing calculated values for N, median, and 95% confidence interval for a numeric column grouped by another column.

    -   **n_percent_ci.R** - The function in this file creates statistical summary columns containing calculated values for N, overall percent, and 95% confidence interval for a categorical column.

    -   **n_percent_ci_grouped.R** - The function in this file creates statistical summary columns containing calculated values for N, overall percent, and 95% confidence interval for a categorical column grouped by another column.

    -   **nums_to_na.R** - The functions in this file convert selected numeric values to NA.

    -   **recoding_factoring_relocating.R** - The functions in this file recode character columns to numeric columns, convert the numeric columns into factors, and then relocate the factor versions of the columns directly after the numeric versions. 

    -   **time_series.R** - The function in this file creates an interactive time series plot for the clinician completion tracker dashboard.

    -   **variable_descriptions.R** - The function in this file generates a data frame of column names and descriptions based on the attributes created in the codebook generation files using the cb_add_col_ attributes function.

- **sections**

    -   **clinician_screening_completion_tracker.qmd** - File containing code for creating the mock clinician screening completion tracker dashboard.

    -   **detect_tool_pilot_dashboard.qmd** - File containing code for creating the DETECT-RPC tool dashboard.

    -   **recruitment_and_scheduling_tracker.qmd** - File containing code for creating the mock recruitment and scheduling tracker dashboard.

    -   **screening_tool_dashboard.qmd** - File containing code for creating the mock screening tool tracker dashboard.

[Top](#top)

# File naming conventions

* Separate data cleaning and data analysis into separate Rmd files.
  - Data cleaning files should be named: 
    + data_[order number]_[purpose]
    + Example: data_03_prep_for_sna
  - Analysis files that do not directly create a table or figure should be
    named: 
    + analysis_[order number]_[brief summary of content]
    + Example: analysis_01_exploratory
  - Analysis files that DO directly create a table or figure should be named:
    + table_[brief summary of content] or 
    + fig_[brief summary of content]
    + Example: table_network_characteristics

* Images should be png and should be saved to the img folder and given a 
  descriptive name.

* RDS, RData, CSV, Excel, etc. files should be saved to the `data/` folder and
  given a descriptive name.