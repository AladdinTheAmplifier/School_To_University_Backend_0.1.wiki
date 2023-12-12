## Adding Inquiry Student Details 

### Mock Request for adding Inquiry Student Details 

```
Api : 
```

```
{
  "inquiryStudentDetails": {
    "studentName": "Ibrahim",``
    "studentAge": "25",
    "parentName": "Md Sadiq Razvi",
    "previousSchool": "The Oxford",
    "phoneNumber": "7411820114",
    "whatsappNumber": "7411820114",
    "emailAddress": "ibrahim@gmail.com"
  }
}

Expected output for adding Inquiry Student Details

{
  "inquiryStudentDetails": {
    "inquiryStudentDetailsId": "0001",
    "studentName": "Ibrahim",
    "studentAge": "25",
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
Api : 
```
```
{
  "inquiryStudentDetails": {
    "studentName": "Md Ibrahim Razvi",
    "studentAge": "25",
    "parentName": "Md Sadiq Razvi",
    "previousSchool": "The Oxford",
    "phoneNumber": "7411820114",
    "whatsappNumber": "7411820114",
    "emailAddress": "ibrahim@gmail.com"
  }
}

Expected output for Updating Inquiry Student Details

{
  "inquiryStudentDetails": {
    "inquiryStudentDetailsId": "0001",
    "studentName": "Md Ibrahim Razvi",
    "studentAge": "25",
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
# Api : 
```
```
{
  "inquiryStudentDetails": {
    "phoneNumber": "7411820114"
  }
}

Expected output for search Inquiry Student Details based on given parameter.

{
  "inquiryStudentDetails": {
    "inquiryStudentDetailsId": "0001",
    "studentName": "Md Ibrahim Razvi",
    "studentAge": "25",
    "parentName": "Md Sadiq Razvi",
    "previousSchool": "The Oxford",
    "phoneNumber": "7411820114",
    "whatsappNumber": "7411820114",
    "emailAddress": "ibrahim@gmail.com"
  }
}
```
***
### Mock Request for Delete Inquiry Student Details based on given parameter.
```
# Api : 
```
```
{
  "inquiryStudentDetails": {
    "phoneNumber": "7411820114"
  }
}

Expected output for search Inquiry Student Details based on given parameter.

{
  "inquiryStudentDetails": {
    "inquiryStudentDetailsId": "0001",
    "studentName": "Md Ibrahim Razvi",
    "studentAge": "25",
    "parentName": "Md Sadiq Razvi",
    "previousSchool": "The Oxford",
    "phoneNumber": "7411820114",
    "whatsappNumber": "7411820114",
    "emailAddress": "ibrahim@gmail.com"
  }
}
```
***
### Expected output for get list of Inquiry Student Details.
```
# Api : 
```
```
{
  "listOfinquiryStudentDetails": [
    {
      "inquiryStudentDetails": {
        "inquiryStudentDetailsId": "0001",
        "studentName": "Ibrahim",
        "studentAge": "25",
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
        "studentAge": "26",
        "parentName": "Kavitah Ma'am",
        "previousSchool": "ABS",
        "phoneNumber": "7554488555",
        "whatsappNumber": "7554488555",
        "emailAddress": "kiran@gmail.com"
      }
    },
    {
      "inquiryStudentDetails": {
        "inquiryStudentDetailsId": "0001",
        "studentName": "Rahul",
        "studentAge": "26",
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
