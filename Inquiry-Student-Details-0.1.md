## Adding Inquiry Student Details 

### Mock Request for adding Inquiry Student Details 

```
# API : 
```

```
{
  "inquiryStudentDetails": {
    "studentName": "Ibrahim",``
    "studentAge": "6",
    "classToBeAdmitted" : "2nd",
    "parentName": "Md Sadiq Razvi",
    "previousSchool": "The Oxford",
    "phoneNumber": "7411820114",
    "whatsappNumber": "7411820114",
    "emailAddress": "ibrahim@gmail.com"
  }
}
```
Expected output for adding Inquiry Student Details
```
{
  "inquiryStudentDetails": {
    "inquiryStudentDetailsId": "0001",
    "studentName": "Ibrahim",
    "studentAge": "7",
    "classToBeAdmitted" : "2nd",
    "parentName": "Md Sadiq Razvi",
    "previousSchool": "The Oxford",
    "phoneNumber": "7411820114",
    "whatsappNumber": "7411820114",
    "emailAddress": "ibrahim@gmail.com"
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
  "inquiryStudentDetails": {
    "studentName": "Md Ibrahim Razvi",
    "studentAge": "7",
    "classToBeAdmitted" : "3rd",
    "parentName": "Md Sadiq Razvi",
    "previousSchool": "The Oxford",
    "phoneNumber": "7411820114",
    "whatsappNumber": "7411820114",
    "emailAddress": "ibrahim@gmail.com"
  }
}
```
Expected output for Updating Inquiry Student Details
```
{
  "inquiryStudentDetails": {
    "inquiryStudentDetailsId": "0001",
    "studentName": "Md Ibrahim Razvi",
    "studentAge": "7",
    "classToBeAdmitted" : "3rd",
    "parentName": "Md Sadiq Razvi",
    "previousSchool": "The Oxford",
    "phoneNumber": "7411820114",
    "whatsappNumber": "7411820114",
    "emailAddress": "ibrahim@gmail.com"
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
  "inquiryStudentDetails": {
    "phoneNumber": "7411820114"
  }
}
```
Expected output for search Inquiry Student Details based on given parameter.
```
{
  "inquiryStudentDetails": {
    "inquiryStudentDetailsId": "0001",
    "studentName": "Md Ibrahim Razvi",
    "studentAge": "7",
    "classToBeAdmitted" : "3rd",
    "parentName": "Md Sadiq Razvi",
    "previousSchool": "The Oxford",
    "phoneNumber": "7411820114",
    "whatsappNumber": "7411820114",
    "emailAddress": "ibrahim@gmail.com"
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
  "inquiryStudentDetails": {
    "inquiryStudentDetailsId": "0001"
  }
}
```
Expected output for Delete Inquiry Student Details based on given parameter / ID.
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
  "listOfinquiryStudentDetails": [
    {
      "inquiryStudentDetails": {
        "inquiryStudentDetailsId": "0001",
        "studentName": "Ibrahim",
        "studentAge": "6",
        "classToBeAdmitted" : "2nd",
        "parentName": "Ibrahim",
        "previousSchool": "Ibrahim",
        "phoneNumber": "Ibrahim",
        "whatsappNumber": "Ibrahim",
        "emailAddress": "Ibrahim"
      }
    },
    {
      "inquiryStudentDetails": {
        "inquiryStudentDetailsId": "0002",
        "studentName": "Kiran",
        "studentAge": "4",
        "classToBeAdmitted" : "1st",
        "parentName": "Kavitah Ma'am",
        "previousSchool": "ABS",
        "phoneNumber": "7554488555",
        "whatsappNumber": "7554488555",
        "emailAddress": "kiran@gmail.com"
      }
    },
    {
      "inquiryStudentDetails": {
        "inquiryStudentDetailsId": "0003",
        "studentName": "Rahul",
        "studentAge": "8",
        "classToBeAdmitted" : "4th",
        "parentName": "Ramesh",
        "previousSchool": "Sri vidyanicaten",
        "phoneNumber": "8754962475",
        "whatsappNumber": "8754962475",
        "emailAddress": "rahul@gmail.com"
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
  "listOfinquiryStudentDetails": [
    {
      "inquiryStudentDetails": {
        "inquiryStudentDetailsId": "0001",
        "studentName": "Ibrahim",
        "parentName": "Sadiq",
        "classToBeAdmitted" : "2nd",
        "phoneNumber": "Ibrahim",
        "Status": "Pending Follow-up"
      }
    },
    {
      "inquiryStudentDetails": {
        "inquiryStudentDetailsId": "0002",
        "studentName": "Kiran",
        "parentName": "Kavitah Ma'am",
        "classToBeAdmitted" : "1st",
        "phoneNumber": "7554488555",
        "Status": "Admission Taken / Completed"
      }
    },
    {
      "inquiryStudentDetails": {
        "inquiryStudentDetailsId": "0003",
        "studentName": "Rahul",
        "parentName": "Ramesh",
        "classToBeAdmitted" : "4th",
        "phoneNumber": "8754962475",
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
Expected output for Inquiry Student Details based on Pending Follow-up
```
{
  "listOfinquiryStudentDetails": [
    {
      "inquiryStudentDetails": {
        "inquiryStudentDetailsId": "0001",
        "studentName": "Ibrahim",
        "parentName": "Sadiq",
        "classToBeAdmitted" : "2nd",
        "phoneNumber": "Ibrahim",
        "Status": "Pending Follow-up"
      }
    },
    {
      "inquiryStudentDetails": {
        "inquiryStudentDetailsId": "0002",
        "studentName": "Kiran",
        "parentName": "Kavitah Ma'am",
        "classToBeAdmitted" : "1st",
        "phoneNumber": "7554488555",
        "Status": "Pending Follow-up"
      }
    },
    {
      "inquiryStudentDetails": {
        "inquiryStudentDetailsId": "0003",
        "studentName": "Rahul",
        "parentName": "Ramesh",
        "classToBeAdmitted" : "4th",
        "phoneNumber": "8754962475",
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
  "inquiryStudentDetails": {
    "inquiryStudentDetailsId": "0003"
  }
}
```
Expected output for search Inquiry Student Details based on given parameter.
```
{
  "inquiryStudentDetails": {https://github.com/AladdinTheAmplifier/School_To_University_Backend_0.1/wiki/_new
    "inquiryStudentDetailsId": "0001",
    "studentName": "Md Ibrahim Razvi",
    "studentAge": "7",
    "classToBeAdmitted" : "3rd",
    "parentName": "Md Sadiq Razvi",
    "previousSchool": "The Oxford",
    "phoneNumber": "7411820114",
    "whatsappNumber": "7411820114",
    "emailAddress": "ibrahim@gmail.com"
  }
}
