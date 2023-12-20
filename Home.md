
# SmartSchedule - All-in-One Calendar App
<img src="https://github.com/GrantHouch/Group123/blob/main/images/Calender_Logo_Refined.png" alt="Calendar Logo" width="200"/>

Welcome to the SmartSchedule GitHub Wiki! SmartSchedule is a comprehensive all in one schedule application designed to streamline your scheduling needs. Below, you'll find information on installation, features, usage instructions, and how to contribute to the project.


# Explanation on how the app works and diagrams : 





# Frontend Documentation :
- Main app based on Thunkable from the user end 
![](https://github.com/GrantHouch/Group123/blob/main/images/Frontend.png)


- Our app link on Thunkable is here : https://x.thunkable.com/projects/6571e332785ed6734eda7a88/03f1d70c-dddc-4815-852b-69bf03bdc300/designer

### Screenshots of frontend First time setup block code : 

![](https://github.com/GrantHouch/Group123/blob/main/images/Thunkable%20Blocks.png)


1. **First Time Setup:**
    - User clicks the "First Time Setup" button.
    - Thunkable redirects to the web viewer.

2. **Web Viewer Setup:**
    - Displays sign-up page with Brightspace form.

3. **Backend Connection:**
    - Web viewer's code connects to Brightspace via Python webscraper.

4. **User Inputs Credentials:**
    - Enters Brightspace username and password.

5. **Python Script Communication:**
    - Webviewer extracts data from brightspace and sends message to thunkable 
    - Thunkable block code filters and processes messages from Webviewer pythong script.

6. **Filtering Output:**
    - Extracts calendar token, email, and password.
    - Removes unnecessary characters.

7. **Storage of Credentials:**
    - Thunkable securely stores extracted information withing Firebase RTDB.

### Screenshots of frontend Sign in block code : 







# Backend Documentation : 

### API and cloud function Overview : 

### Database Schema : 
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "properties": {
    "eUZWUbjd1pfEbxVlazMkrPoGOSM2": {
      "type": "object",
      "properties": {
        "Token": {
          "type": "string",
          "format": "uri"
        },
        "Verification": {
          "type": "boolean"
        }
      },
      "required": ["Token", "Verification"]
    },
    "t9itgAyhr5UV273o2WsB8NFb5dh2": {
      "type": "object",
      "properties": {
        "Token": {
          "type": "string",
          "format": "uri"
        },
        "Verification": {
          "type": "boolean"
        }
      },
      "required": ["Token", "Verification"]
    },
    "yARI5BfdT6ZMMMdyzyIBWGdaK983": {
      "type": "object",
      "properties": {
        "Token": {
          "type": "string",
          "format": "uri"
        },
        "Verification": {
          "type": "boolean"
        }
      },
      "required": ["Token", "Verification"]
    },
    "zHFyYQYRj5gRd9UTLZkNpMf8eon1": {
      "type": "object",
      "properties": {
        "Token": {
          "type": "string",
          "format": "uri"
        },
        "Verification": {
          "type": "boolean"
        }
      },
      "required": ["Token", "Verification"]
    }
  }
}

### Screenshots of cloud function: 

