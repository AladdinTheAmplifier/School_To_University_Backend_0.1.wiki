## Adding Inquiry Student Details 

### Mock Request for adding Inquiry Student Details 
```
# API : 
```
```
{
  "inquiryStudent": {
    "inquiryStudentName": "Ibrahim",
    "inquiryStudentAge": "6",
    "inquiryClassToBeAdmitted": "2nd",
    "inquiryParentName": "Md Sadiq Razvi",
    "inquiryPreviousSchool": "The Oxford",
    "inquiryPhoneNumber": "7411820114",
    "inquiryWhatsappNumber": "7411820114",
    "inquiryEmailAddress": "ibrahim@gmail.com",
    "inquiryDate": "0512/2023",
    "inquiryFollowUpCallLogs": {
      "inquiryCallLogId": "0001",
      "followUpDate": "21/12/2023",
      "followUpUser": "Kiran",
      "followUpNote": "Not yet",
      "followUpMessage": "Will to take admission",
      "followUpNextDate": "01/12/2023",
      "followUpStatus": "In progress",
      "followedUpCount": "01"
    }
  }
}
```
**Expected output for adding Inquiry Student Details**
```
{
  "inquiryStudent": {
    "inquiryStudentId": "0001",
    "inquiryStudentName": "Ibrahim",
    "inquiryStudentAge": "6",
    "inquiryClassToBeAdmitted": "2nd",
    "inquiryParentName": "Md Sadiq Razvi",
    "inquiryPreviousSchool": "The Oxford",
    "inquiryPhoneNumber": "7411820114",
    "inquiryWhatsappNumber": "7411820114",
    "inquiryEmailAddress": "ibrahim@gmail.com",
    "inquiryDate": "0512/2023",
    "inquiryFollowUpCallLogs": {
      "inquiryCallLogId": "0001",
      "followUpDate": "21/12/2023",
      "followUpUser": "Kiran",
      "followUpNote": "Not yet",
      "followUpMessage": "Will to take admission",
      "followUpNextDate": "01/12/2023",
      "followUpStatus": "In progress",
      "followedUpCount": "01"
    }
  }
}
```
***
### Mock Request for Updating Inquiry Student Details (Based on ID)
```
# API : 
```
```
{
  "inquiryStudent": {
    "inquiryStudentName": "MD Ibrahim Razvi",
    "inquiryStudentAge": "6",
    "inquiryClassToBeAdmitted": "2nd",
    "inquiryParentName": "Md Sadiq Razvi",
    "inquiryPreviousSchool": "The Oxford",
    "inquiryPhoneNumber": "7411820114",
    "inquiryWhatsappNumber": "7411820114",
    "inquiryEmailAddress": "ibrahim@gmail.com",
    "inquiryDate": "0512/2023",
    "inquiryFollowUpCallLogs": {
      "inquiryCallLogId": "0001",
      "followUpDate": "21/12/2023",
      "followUpUser": "Kiran",
      "followUpNote": "Not yet",
      "followUpMessage": "Will to take admission",
      "followUpNextDate": "01/12/2023",
      "followUpStatus": "In progress",
      "followedUpCount": "01"
    }
  }
}
```
**Expected output for Updating Inquiry Student Details**
```
{
  "inquiryStudent": {
    "inquiryStudentId": "0001",
    "inquiryStudentName": "MD Ibrahim Razvi",
    "inquiryStudentAge": "6",
    "inquiryClassToBeAdmitted": "2nd",
    "inquiryParentName": "Md Sadiq Razvi",
    "inquiryPreviousSchool": "The Oxford",
    "inquiryPhoneNumber": "7411820114",
    "inquiryWhatsappNumber": "7411820114",
    "inquiryEmailAddress": "ibrahim@gmail.com",
    "inquiryDate": "0512/2023",
    "inquiryFollowUpCallLogs": {
      "inquiryCallLogId": "0001",
      "followUpDate": "21/12/2023",
      "followUpUser": "Kiran",
      "followUpNote": "Not yet",
      "followUpMessage": "Will to take admission",
      "followUpNextDate": "01/12/2023",
      "followUpStatus": "In progress",
      "followedUpCount": "01"
    }
  }
}
```
***
### To get Inquiry Student Detail based on ID.
```
{
  "inquiryStudent": {
    "inquiryStudentId": "0003"
  }
}
```
**Expected output for search Inquiry Student Details based on given parameter.**
```
{
  "inquiryStudent": {
    "inquiryStudentId": "0001",
    "inquiryStudentName": "MD Ibrahim Razvi",
    "inquiryStudentAge": "6",
    "inquiryClassToBeAdmitted": "2nd",
    "inquiryParentName": "Md Sadiq Razvi",
    "inquiryPreviousSchool": "The Oxford",
    "inquiryPhoneNumber": "7411820114",
    "inquiryWhatsappNumber": "7411820114",
    "inquiryEmailAddress": "ibrahim@gmail.com",
    "inquiryDate": "0512/2023",
    "inquiryFollowUpCallLogs": {
      "inquiryCallLogId": "0001",
      "followUpDate": "21/12/2023",
      "followUpUser": "Kiran",
      "followUpNote": "Not yet",
      "followUpMessage": "Will to take admission",
      "followUpNextDate": "01/12/2023",
      "followUpStatus": "In progress",
      "followedUpCount": "01"
    }
  }
}
```
***
### Mock Request for search Inquiry Student Details based on given parameter.
```
# API :  
```
```
{
  "inquiryStudent": {
    "inquiryPhoneNumber": "7411820114"
  }
}
```
**Expected output for search Inquiry Student Details based on given parameter.**
```
{
  "inquiryStudent": {
    "inquiryStudentId": "0001",
    "inquiryStudentName": "MD Ibrahim Razvi",
    "inquiryStudentAge": "6",
    "inquiryClassToBeAdmitted": "2nd",
    "inquiryParentName": "Md Sadiq Razvi",
    "inquiryPreviousSchool": "The Oxford",
    "inquiryPhoneNumber": "7411820114",
    "inquiryWhatsappNumber": "7411820114",
    "inquiryEmailAddress": "ibrahim@gmail.com",
    "inquiryDate": "0512/2023",
    "inquiryFollowUpCallLogs": {
      "inquiryCallLogId": "0001",
      "followUpDate": "21/12/2023",
      "followUpUser": "Kiran",
      "followUpNote": "Not yet",
      "followUpMessage": "Will to take admission",
      "followUpNextDate": "01/12/2023",
      "followUpStatus": "In progress",
      "followedUpCount": "01"
    }
  }
}
```
***
### Mock Request for Delete Inquiry Student Details based on given parameter / ID.
```
# API : 
```
```
{
  "inquiryStudent": {
    "inquiryStudentId": "0001"
  }
}
```
**Expected output for Delete Inquiry Student Details based on given parameter / ID.**
```
200K Successful 
```
***
### Expected output for get list of Inquiry Student Details.
```
# API : 
```
```
{
  "listOfinquiryStudent": [
    {
      "inquiryStudent": {
        "inquiryStudentId": "0001",
        "inquiryStudentName": "Ibrahim",
        "inquiryStudentAge": "6",
        "inquiryClassToBeAdmitted": "2nd",
        "inquiryParentName": "Ibrahim",
        "inquiryPreviousSchool": "ABC",
        "inquiryPhoneNumber": "8457125689",
        "inquiryWhatsappNumber": "7548526525",
        "inquiryEmailAddress": "ibrahim@gmail.com",
        "inquiryDate": "05/12/2023",
        "inquiryFollowUpCallLogs": {
          "inquiryCallLogId": "0001",
          "followUpDate": "21/12/2023",
          "followUpUser": "Kiran",
          "followUpNote": "Not yet",
          "followUpMessage": "Will to take admission",
          "followUpNextDate": "01/12/2023",
          "followUpStatus": "In progress",
          "followedUpCount": "01"
        }
      }
    },
    {
      "inquiryStudent": {
        "inquiryStudentId": "0002",
        "inquiryStudentName": "Kiran",
        "inquiryStudentAge": "4",
        "inquiryClassToBeAdmitted": "1st",
        "inquiryParentName": "Kavitah Ma'am",
        "inquiryPreviousSchool": "ABS",
        "inquiryPhoneNumber": "7554488555",
        "inquiryWhatsappNumber": "7554488555",
        "inquiryEmailAddress": "kiran@gmail.com",
        "inquiryDate": "05/12/2023",
        "inquiryFollowUpCallLogs": {
          "inquiryCallLogId": "0001",
          "followUpDate": "21/12/2023",
          "followUpUser": "Kiran",
          "followUpNote": "Not yet",
          "followUpMessage": "Will to take admission",
          "followUpNextDate": "01/12/2023",
          "followUpStatus": "In progress",
          "followedUpCount": "01"
        }
      }
    },
    {
      "inquiryStudent": {
        "inquiryStudentId": "0003",
        "inquiryStudentName": "Rahul",
        "inquiryStudentAge": "8",
        "inquiryClassToBeAdmitted": "4th",
        "inquiryParentName": "Ramesh",
        "inquiryPreviousSchool": "Sri vidyanicaten",
        "inquiryPhoneNumber": "8754962475",
        "inquiryWhatsappNumber": "8754962475",
        "inquiryEmailAddress": "rahul@gmail.com",
        "inquiryDate": "05/12/2023",
        "inquiryFollowUpCallLogs": {
          "inquiryCallLogId": "0001",
          "followUpDate": "21/12/2023",
          "followUpUser": "Kiran",
          "followUpNote": "Not yet",
          "followUpMessage": "Will to take admission",
          "followUpNextDate": "01/12/2023",
          "followUpStatus": "In progress",
          "followedUpCount": "01"
        }
      }
    }
  ]
}
```
***
### -> Inquiry Logs (Dashboard)
### To get list of Inquiry Student Details based on start date, end date and class To Be Admitted.
```
# API : 
```
```
{
  "listOfinquiryStudent": [
    {
      "inquiryStudent": {
        "inquiryStudentId": "0001",
        "inquiryStudentName": "Ibrahim",
        "inquiryParentName": "Sadiq",
        "inquiryClassToBeAdmitted" : "2nd",
        "inquiryPhoneNumber": "Ibrahim",
        "Status": "Pending Follow-up"
      }
    },
    {
      "inquiryStudent": {
        "inquiryStudentId": "0002",
        "inquiryStudentName": "Kiran",
        "inquiryParentName": "Kavitah Ma'am",
        "inquiryClassToBeAdmitted" : "1st",
        "inquiryPhoneNumber": "7554488555",
        "Status": "Admission Taken / Completed"
      }
    },
    {
      "inquiryStudent": {
        "inquiryStudentId": "0003",
        "inquiryStudentName": "Rahul",
        "inquiryParentName": "Ramesh",
        "inquiryClassToBeAdmitted" : "4th",
        "inquiryPhoneNumber": "8754962475",
        "Status": "In progress"
      }
    }
  ]
}
```
***
### -> Follow Up History
### Mock Request to get list of Follow Up History for each Student based on Pending Follow-up.
```
# API : 
```
```
{
  "inquiryStudent": {
    "inquiryStudentId": "0001"
  }
}
```
**Expected output for Inquiry Student Details based on Pending Follow-up**
```
{
  "inquiryStudent": {
    "inquiryStudentId": "0001",
    "inquiryStudentName": "Md Ibrahim Razvi",
    "inquiryStudentAge": "7",
    "inquiryClassToBeAdmitted": "3rd",
    "inquiryParentName": "Md Sadiq Razvi",
    "inquiryPreviousSchool": "The Oxford",
    "inquiryPhoneNumber": "7411820114",
    "inquiryWhatsappNumber": "7411820114",
    "inquiryEmailAddress": "ibrahim@gmail.com",
    "inquiryDate": "05/12/2023",
    "listOfInquiryFollowUpCallLogs": [
      {
        "inquiryFollowUpCallLogs": {
          "inquiryCallLogId": "0001",
          "followUpDate": "21/12/2023",
          "followUpUser": "Kiran",
          "followUpNote": "Not yet",
          "followUpMessage": "Will to take admission",
          "followUpNextDate": "01/12/2023",
          "followUpStatus": "In progress",
          "followedUpCount": "01"
        }
      },
      {
        "inquiryFollowUpCallLogs": {
          "inquiryCallLogId": "0002",
          "followUpDate": "03/12/2023",
          "followUpUser": "Kiran",
          "followUpNote": "Not yet",
          "followUpMessage": "We will come to school",
          "followUpNextDate": "08/12/2023",
          "followUpStatus": "In progress",
          "followedUpCount": "02"
        }
      },
      {
        "inquiryFollowUpCallLogs": {
          "inquiryCallLogId": "0003",
          "followUpDate": "08/12/2023",
          "followUpUser": "Kiran",
          "followUpNote": "Done",
          "followUpMessage": "Will to take admission",
          "followUpNextDate": "08/12/2023",
          "followUpStatus": "Completed",
          "followedUpCount": "03"
        }
      }
    ]
  }
}
```
***
### -> School Recieved Call Logs History.
### Mock Request to Add Call Logs History.
```
# API : 
```
```
{
  "inquiryCallLogs": {
    "inquiryCallerName": "Ibrahim",
    "inquiryContactNo": "8457125965",
    "inquiryCallerPurpose": "Any updates on school",
    "inquiryConcernedPerson": "Md Sadiq Razvi",
    "inquiryCallDateAndTime": "21/12/2023 08:53 AM",
    "inquiryCallerMessage": "Hellow S2U",
    "inquiryCallerStatus": "In progress"
  }
}
```
**Expected output for o Add Call Logs History.**
```
{
  "inquiryCallLogs": {
    "inquiryCallLogId": 01,
    "inquiryCallerName": "Ibrahim",
    "inquiryContactNo": "8457125965",
    "inquiryCallerPurpose": "Any updates on school",
    "inquiryConcernedPerson": "Md Sadiq Razvi",
    "inquiryCallDateAndTime": "21/12/2023 08:53 AM",
    "inquiryCallerMessage": "Hellow S2U",
    "inquiryCallerStatus": "In progress"
  }
}
```
***
### Mock Request to update Call Logs History.
```
# API : 
```
```
{
  "inquiryCallLogs": {
    "inquiryCallerName": "Ibrahim",
    "inquiryContactNo": "8457125965",
    "inquiryCallerPurpose": "Any updates on school",
    "inquiryConcernedPerson": "Md Sadiq Razvi",
    "inquiryCallDateAndTime": "21/12/2023 08:53 AM",
    "inquiryCallerMessage": "Hellow S2U",
    "inquiryCallerStatus": "In progress"
  }
}
```
**Expected output for o update Call Logs History.**
```
{
  "inquiryCallLogs": {
    "inquiryCallLogId": 01,
    "inquiryCallerName": "Ibrahim",
    "inquiryContactNo": "8457125965",
    "inquiryCallerPurpose": "Any updates on school",
    "inquiryConcernedPerson": "Md Sadiq Razvi",
    "inquiryCallDateAndTime": "21/12/2023 08:53 AM",
    "inquiryCallerMessage": "Hellow S2U",
    "inquiryCallerStatus": "In progress"
  }
}
```
***
### Mock Request for Delete Call Logs History based on given parameter / ID.
```
# API : 
```
```
{
  "inquiryCallLogs": {
    "inquiryCallLogId": "0001"
  }
}
```
**Expected output for for Delete Call Logs History based on given parameter / ID.**
```
200K Successful 
```
***
