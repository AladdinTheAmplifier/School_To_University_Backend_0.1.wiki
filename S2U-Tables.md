```
----------------
# Tables to be created
## s2u.inquiry_follow_up_call_logs
## s2u.inquiry_student_details
## s2u.school_call_logs
----------------
```
```
-------------------------------------------------
# INQUIRY FOLLOW UP CALL LOGS
-------------------------------------------------
```
```
create table inquiry_follow_up_call_logs(
    follow_up_call_log_id INT PRIMARY KEY GENERATED ALWAYS AS IDENTITY  NOT NULL,
    follow_up_date VARCHAR(50) NOT NULL,
	follow_up_user VARCHAR(50) NULL, 
	follow_up_message VARCHAR(250) NULL,
	follow_up_next_date VARCHAR(50) NOT NULL,
	follow_up_status VARCHAR(50) NOT NULL,
	follow_up_count VARCHAR(50) NOT NULL,
	created_by VARCHAR(50) NULL,
    created_date TIMESTAMP(3) NULL,
    updated_by VARCHAR(50) NULL,
    updated_date TIMESTAMP(3) NULL,
    is_active INT NULL);
```
```
-------------------------------------------------
# INQUIRY STUDENT DETAILS
-------------------------------------------------
```
```
CREATE TABLE inquiry_student_details(
  
	     inquiry_student_id INT PRIMARY KEY GENERATED ALWAYS AS IDENTITY  NOT NULL,
	     inquiry_student_name VARCHAR(250) NOT NULL,
	     inquiry_student_birthday VARCHAR(50) NULL,
	     inquiry_student_age INT NOT NULL,
	     inquiry_parent_name VARCHAR(250) NOT NULL,
	     inquiry_phone_number VARCHAR(50) NULL,
	     inquiry_whatsapp_number VARCHAR(50) NULL,
	     inquiry_email_address VARCHAR(250) NULL,
		 inquiry_class_to_be_admitted VARCHAR(250) NULL,
	     inquiry_previous_school VARCHAR(250) NULL,
		 follow_up_call_log_id INT,
		 is_active INT NULL,
	     created_by VARCHAR(50) NULL,
         created_date TIMESTAMP(3) NULL,
         updated_by VARCHAR(50) NULL,
         updated_date TIMESTAMP(3) NULL,
    CONSTRAINT FK_follow_up_call_log_id  FOREIGN KEY (follow_up_call_log_id) REFERENCES inquiry_student_details (inquiry_student_id));
```
```
-------------------------------------------------
# SCHOOL CALL LOGS
-------------------------------------------------
```
```
CREATE TABLE school_received_call_logs(
		inquiry_call_log_id SERIAL PRIMARY KEY NOT NULL,
		inquiry_caller_name VARCHAR(250),
		inquiry_contact_no VARCHAR(50),
		inquiry_caller_purpose VARCHAR(250),
		inquiry_concerned_person VARCHAR(250),
		inquiry_call_date_time VARCHAR(50),
		inquiry_caller_message VARCHAR(250),
		inquiry_caller_status VARCHAR(250),
		created_by VARCHAR(50) NOT NULL,
		created_date TIMESTAMP(3) NOT NULL,
		updated_by VARCHAR(50) NULL,
		updated_date TIMESTAMP(3) NULL,
		is_active INT NOT NULL
		);
```
