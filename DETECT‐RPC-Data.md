The DETECT-RPC data should not be stored in this repository because it must be securely stored and transferred to protect participants' privacy. Files uploaded to GitHub are available to the public by default and are not considered secure. Therefore, the DETECT-RPC data should be accessed through API or stored in the UTHealth SharePoint Document Library. The following section contains an overview of the relevant data for this repository and how it can be accessed.

# Overview and Location of the Relevant Data

The relevant data for this repository include:

1. DETECT-RPC tool data (both from the pilot and actual study runs).
    - Link click data for reporting guidance and elder abuse type.
2. APS reports data.

[Top](#top)

### DETECT-RPC tool data

A 2-week pilot run of the DETECT-RPC tool was conducted from 11/11/2024 to 11/25/2024 using REDcap. This pilot data can be accessed on Sharepoint. 

To download the pilot data, complete the following steps after you have cloned the r33_dashboards repository to your computer.

1. There will be a folder at the top level of your local repository called data/. Git and GitHub ignore it. This means that any files -- including data files -- you add to this folder will only exist on your local computer. They will not be synced with the public GitHub repository.

2. Download the entire folder named **detect_tool_pilot** from the UTHealth [SharePoint Document Library folder](https://uthtmc.sharepoint.com/:f:/r/sites/SPHDETECT-RPC/Shared%20Documents/DETECT-RPC%20R61%20R33%202022/Study%20Operations/DETECT-RPC%20Tool%20Development/Pilot%20Test/data?csf=1&web=1&e=BdtNUc). This is the path to access it: **Documents > DETECT-RPC R61 R33 2022 > Study Operations > DETECT-RPC Tool Development > Pilot Test > data > detect_tool_pilot**.

3. Move the **detect_tool_pilot** folder to the data folder you created in your local repository in step 1 above. You'll need to unzip the folder first.

The actual study data can be accessed directly from [REDCap using API](#redcap).

[Top](#top)

#### Link click data 

Two kinds of clickable links were provided to clinicians within the DETECT-RPC tool survey:

1.  Four state-specific elder abuse reporting guidance links (one each for TX, MD, CA, AL). [List of links](https://uthtmc.sharepoint.com/:w:/r/sites/SPHDETECT-RPC/Shared%20Documents/DETECT-RPC%20R61%20R33%202022/Study%20Operations/DETECT-RPC%20Tool%20Development/Reporting%20guidance/UTHealth%20Links/Links.docx?d=w717505dd07db490ca70554546a5e2180&csf=1&web=1&e=XnG9RP)
2. One link that provides an explanation of the different elder mistreatment types. [Link](https://go.uth.edu/elder_abuse_definitions)

We are tracking the click data for these links, which can be exported directly from [the GO UTHealth site using API](#go-ut-health):

[Top](#top)

### APS reports data

We track APS reporting by our study clinicians through a REDCap survey, and this data can be accessed through the [REDCap API](#redcap).
 
[Top](#top)

# Accessing Data through API

Besides the DETECT tool pilot data deleted from REDCap and stored on SharePoint, all the related data for this repository can be accessed using API. The following are instructions for getting the REDCap and Go UTHealth API tokens.

## REDCap 

1. Log into REDCap and open the relevant project.
2. On the navigation menu on the left, click on the `API` menu item.

    ![image](https://github.com/user-attachments/assets/cc19dd2c-9fbf-487f-af22-9e0d9ddb5852)

3. Click on `Request Api token` to obtain a token that is unique to your user ID and the specific project and should not be shared. When the request has been submitted, a "Request pending" note appears next to the `Request Api token` button.
  ![image](https://github.com/user-attachments/assets/18df54e6-1033-40ee-b3d8-a17956e9ce4e)
4. You will receive an email notification once your token has been granted.
5. You can copy your token from the area highlighted in the screenshot below and save it on your system using the keyring package in R (instructions for this are in the relevant data management files).
  ![image](https://github.com/user-attachments/assets/448cf8ff-baa1-4c8d-9f0c-12707b89f049)


## Go UT Health
The API bearer tokens for GO UTHealth REST API are not specific to the user log-ins or the link data being accessed. People on the same team can use the same bearer tokens. An application name and bearer token have been saved in a [file on SharePoint](https://uthtmc.sharepoint.com/:w:/r/sites/SPHDETECT-RPC/Shared%20Documents/DETECT-RPC%20R61%20R33%202022/Study%20Operations/DETECT%20Tool%20Links%20Go%20UTHealth%20API%20Token%20Credentials.docx?d=w3a6c07e610384bc4bee9dfe1f2f29dde&csf=1&web=1&e=9vk97F). Here is the file path: **Documents > DETECT-RPC R61 R33 2022 > Study Operations >** DETECT Tool Links Go UTHealth API Token Credentials.docx. But if a new token needs to be generated, the following steps can be followed:

1. Go to https://go.uth.edu/ and sign in using your UTHealth credentials.
2. On the navigation menu, select `Developer tools` > `REST API Tools`.
![image](https://github.com/user-attachments/assets/5560771a-26f8-4c70-99ed-b0cdafb293c7)
3. Create a client application name and click on `Request A Bearer Token`. 
![image](https://github.com/user-attachments/assets/3580e455-2bc7-4e2e-8ea7-fb7cec2be560)
4. The token will be generated automatically in a callout message from where it can be copied.
![image](https://github.com/user-attachments/assets/2373ec0e-eb22-4d7e-ad01-8ddc1e75087c)



[Top](#top)

If you are an IRB-approved investigator or research assistant, please contact Brad Cannell (Michael.B.Cannell@uth.tmc.edu) for access to the SharePoint Document Library and Sunil Matthew (Matthew.Mathew@UTSouthwestern.edu) for access to the REDcap projects.

You must securely store the data on your computer. If you aren't sure how to do that, please contact Brad Cannell (Michael.B.Cannell@uth.tmc.edu).

[Top](#top)

