# DETECT-RPC Data

The DETECT-RPC data should not be stored in this repository because it must be securely stored and transferred to protect participants' privacy. Files uploaded to GitHub are available to the public by default and are not considered secure. Therefore, the planned location for storing the DETECT-RPC data is in a UTHealth SharePoint Document Library. The following section contains an overview of the relevant data for this repository and how it can be accessed.

# Overview of the relevant data and where it is stored

The relevant data for this repository include:

1. DETECT-RPC tool data (both from the pilot and actual runs of the study).
  - Link click data for reporting guidance and elder abuse type.
2. APS reports data.

The survey instruments for DETECT-RPC and APS reporting are on REDCap.

### DETECT-RPC tool data

A 2-week pilot run of the DETECT-RPC tool was conducted from 11/11/2024 to 11/25/2023 using REDcap. As we are currently in the planning phase of the study, the actual study data has not been yet collected, but the pilot data can be accessed on Sharepoint.

Changes have been made to the survey instrument since the pilot study was conducted so the the pilot data in the REDcap may not be accurate. 

To download the pilot data, complete the following steps after you have cloned the detect_fu_interviews_public repository to your computer.

1. There will be a folder at the top level of your local repository called data/. It is ignored by git and GitHub. This means that any files -- including data files -- you add to this folder will only exist on your local computer. They will not be synced with the public GitHub repository.

2. Download the entire folder named data from the the UTHealth [SharePoint Document Library folder](https://uthtmc.sharepoint.com/:f:/r/sites/SPHDETECT-RPC/Shared%20Documents/DETECT-RPC%20R61%20R33%202022/Study%20Operations/DETECT-RPC%20Tool%20Development/Pilot%20Test/data?csf=1&web=1&e=BdtNUc). This is the path to access it: Documents > DETECT-RPC R61 R33 2022 > Study Operations > DETECT-RPC Tool Development > Pilot Test > data.

3. Move the contents of that folder (not the folder itself) to the data folder you created in your local repository in step 1 above. You may have to unzip the folder first.

Your repository should now have all of the raw and cleaned individual data sets.

You must securely store the analysis data on your computer. If you aren't sure how to do that, please contact Brad Cannell (Michael.B.Cannell@uth.tmc.edu).

#### Link click data 

Two kinds of clickable links were provided to clinicians within the DETECT-RPC tool survey:

1.  Four state-specific elder abuse reporting guidance links (one each for TX, MD, CA, AL). [List of links](https://uthtmc.sharepoint.com/:w:/r/sites/SPHDETECT-RPC/Shared%20Documents/DETECT-RPC%20R61%20R33%202022/Study%20Operations/DETECT-RPC%20Tool%20Development/Reporting%20guidance/UTHealth%20Links/Links.docx?d=w717505dd07db490ca70554546a5e2180&csf=1&web=1&e=XnG9RP)
2. One link that provides an explanation of the different elder mistreatment types. [Link](https://go.uth.edu/elder_abuse_definitions)

We are tracking the click data for these links which can be exported from the [GO UTHealth site](https://apps.uth.edu/go/pages/welcome.xhtml) using the following instructions:

1. Sign in using your UTHealth credentials.
2. Near the bottom right of the home page, click on `Click here to view all URLs`

![image](https://github.com/user-attachments/assets/e7a6b807-9781-497c-a372-fae23485c05d)

3. Enter the link slug (last part of URL e.g. the slug for the link <https://go.uth.edu/elder_abuse_definitions> is elder_abuse_definitions) into the slug filter box and then click on `View`. 

![image](https://github.com/user-attachments/assets/3dfd900b-f21a-44b5-89a3-5efcc6a61897)

4. Under *Traffic Report* click on `click here to run a custom report by date range`.

![image](https://github.com/user-attachments/assets/73969af9-5d36-4ede-b316-ddfaaad8dafd)

5. Enter the appropriate date range, run the report and then click on `Excel` to download the data.

![image](https://github.com/user-attachments/assets/d36dedfa-e7fa-4746-9107-4f40c655518e)

### APS Reports data

We track APS reporting by our study clinicians through a REDcap survey and this data can be exported from REDCap. 

If you are an IRB approved investigator or research assistant, please contact Brad Cannell (Michael.B.Cannell@uth.tmc.edu) for access to the SharePoint Document Library and Sunil Matthew (Matthew.Mathew@UTSouthwestern.edu) for access to the REDcap projects.



