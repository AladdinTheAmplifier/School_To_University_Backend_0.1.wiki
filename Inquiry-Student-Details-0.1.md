## Adding Inquiry Student Details 

### Mock Request for adding Inquiry Student Details 

```
# API : 
```

```
{
  "inquiryStudent": {
    "inquiryStudentName": "Ibrahim",``
    "inquiryStudentAge": "6",
    "inquiryClassToBeAdmitted" : "2nd",
    "inquiryParentName": "Md Sadiq Razvi",
    "inquiryPreviousSchool": "The Oxford",
    "inquiryPhoneNumber": "7411820114",
    "inquiryWhatsappNumber": "7411820114",
    "inquiryEmailAddress": "ibrahim@gmail.com",
    "inquiryDate" : "0512/2023"
  }
}
```
**Expected output for adding Inquiry Student Details**
```
{
  "inquiryStudent": {
    "inquiryStudentId": "0001",
    "inquiryStudentName": "Ibrahim",
    "inquiryStudentAge": "7",
    "inquiryClassToBeAdmitted" : "2nd",
    "inquiryParentName": "Md Sadiq Razvi",
    "inquiryPreviousSchool": "The Oxford",
    "inquiryPhoneNumber": "7411820114",
    "inquiryWhatsappNumber": "7411820114",
    "inquiryEmailAddress": "ibrahim@gmail.com",
    "inquiryDate" : "0512/2023"
  }
}
```
***
### Mock Request for Updating Inquiry Student Details (Based on query parameter)
```
# API : 
```
```
{
  "inquiryStudent": {
    "inquiryStudentName": "Md Ibrahim Razvi",
    "inquiryStudentAge": "7",
    "inquiryClassToBeAdmitted" : "3rd",
    "inquiryParentName": "Md Sadiq Razvi",
    "inquiryPreviousSchool": "The Oxford",
    "inquiryPhoneNumber": "7411820114",
    "inquiryWhatsappNumber": "7411820114",
    "inquiryEmailAddress": "ibrahim@gmail.com",
    "inquiryDate" : "0512/2023"
  }
}
```
**Expected output for Updating Inquiry Student Details**
```
{
  "inquiryStudent": {
    "inquiryStudentId": "0001",
    "inquiryStudentName": "Md Ibrahim Razvi",
    "inquiryStudentAge": "7",
    "inquiryClassToBeAdmitted" : "3rd",
    "inquiryParentName": "Md Sadiq Razvi",
    "inquiryPreviousSchool": "The Oxford",
    "inquiryPhoneNumber": "7411820114",
    "inquiryWhatsappNumber": "7411820114",
    "inquiryEmailAddress": "ibrahim@gmail.com",
    "inquiryDate" : "0512/2023"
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
    "inquiryStudentName": "Md Ibrahim Razvi",
    "inquiryStudentAge": "7",
    "inquiryClassToBeAdmitted" : "3rd",
    "inquiryParentName": "Md Sadiq Razvi",
    "inquiryPreviousSchool": "The Oxford",
    "inquiryPhoneNumber": "7411820114",
    "inquiryWhatsappNumber": "7411820114",
    "inquiryEmailAddress": "ibrahim@gmail.com",
    "inquiryDate" : "0512/2023"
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
200 Successful 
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
        "inquiryClassToBeAdmitted" : "2nd",
        "inquiryParentName": "Ibrahim",
        "inquiryPreviousSchool": "ABC",
        "inquiryPhoneNumber": "8457125689",
        "inquiryWhatsappNumber": "7548526525",
        "inquiryEmailAddress": "ibrahim@gmail.com",
	"inquiryDate" : "0512/2023"
      }
    },
    {
      "inquiryStudent": {
        "inquiryStudentId": "0002",
        "inquiryStudentName": "Kiran",
        "inquiryStudentAge": "4",
        "inquiryClassToBeAdmitted" : "1st",
        "inquiryParentName": "Kavitah Ma'am",
        "inquiryPreviousSchool": "ABS",
        "inquiryPhoneNumber": "7554488555",
        "inquiryWhatsappNumber": "7554488555",
        "inquiryEmailAddress": "kiran@gmail.com",
	"inquiryDate" : "0512/2023"
      }
    },
    {
      "inquiryStudent": {
        "inquiryStudentId": "0003",
        "inquiryStudentName": "Rahul",
        "inquiryStudentAge": "8",
        "inquiryClassToBeAdmitted" : "4th",
        "inquiryParentName": "Ramesh",
        "inquiryPreviousSchool": "Sri vidyanicaten",
        "inquiryPhoneNumber": "8754962475",
        "inquiryWhatsappNumber": "8754962475",
        "inquiryEmailAddress": "rahul@gmail.com",
	"inquiryDate" : "0512/2023"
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
### Follow Up History
### Tor get list of Inquiry Student Details based on Pending Follow-up
```
# API : 
```
**Expected output for Inquiry Student Details based on Pending Follow-up**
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
        "Status": "Pending Follow-up"
      }
    },
    {
      "inquiryStudent": {
        "inquiryStudentId": "0003",
        "inquiryStudentName": "Rahul",
        "inquiryParentName": "Ramesh",
        "inquiryClassToBeAdmitted" : "4th",
        "inquiryPhoneNumber": "8754962475",
        "Status": "Pending Follow-up"
      }
    }
  ]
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
  "inquiryStudent": {https://github.com/AladdinTheAmplifier/School_To_University_Backend_0.1/wiki/_new
    "inquiryStudentId": "0001",
    "inquiryStudentName": "Md Ibrahim Razvi",
    "inquiryStudentAge": "7",
    "inquiryClassToBeAdmitted" : "3rd",
    "inquiryParentName": "Md Sadiq Razvi",
    "inquiryPreviousSchool": "The Oxford",
    "inquiryPhoneNumber": "7411820114",
    "inquiryWhatsappNumber": "7411820114",
    "inquiryEmailAddress": "ibrahim@gmail.com"
  }
}
