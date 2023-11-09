## Task 12.6 เพิ่ม Code ส่วน Timestamp
* ทดสอบ Timestamp แบบ set เวลา และไม่เชื่อมอินเทอร์เน็ต
![image](https://github.com/Petchpsk/lifelog/assets/122765788/e0d6bfff-4ef9-47a1-ac06-51ec7d4e0df2)

**ปัญหา :** เมื่อไม่มีไฟเลี้ยงแล้วจ่ายไฟเลี้ยงแล้วเวลาจะถูก set เป็นเวลาที่ตั้งไว้
![image](https://github.com/Petchpsk/lifelog/assets/122765788/d6b01a66-8418-441f-bb73-5758a962d27b)

* เพิ่ม Code ส่วน Timestamp NTP Client
![image](https://github.com/Petchpsk/lifelog/assets/122765788/38c20cad-dfe8-4ffa-835c-e545b3817af4)

* เปลี่ยนชื่อไฟล์รูปภาพเป็น Timestamp และเก็บใน S3 

**Serial Moniter**

![image](https://github.com/Petchpsk/lifelog/assets/122765788/3736a647-9645-4e7b-834e-e50203fd5ac8)

**ส่วนที่แสดงผลใน S3**

![image](https://github.com/Petchpsk/lifelog/assets/122765788/a47dcedc-7fb2-4b02-aa46-a180f8e94ce5)




