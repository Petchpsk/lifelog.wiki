## Task 8.2 เขียนที่มาและความสำคัญ
* เขียนที่มาและความสำคัญของโครงงาน

## Task 8.3 เขียนวัตถุประสงค์
* เขียนวัตถุประสงค์ ขอบเขตของโครงงาน และประโยชน์ของโครงงาน

## Task 9 เก็บรูปภาพจาก esp32-cam to S3 bucket
* สร้าง S3 bucket โดยใช้ AWS CloudFormation และเก็บบันทึกรูปภาพที่ตั้งเวลาถ่ายโดยใช้ esp32-cam ไว้ใน S3 bucket โดยส่งผ่าน endpoint

![t2](https://github.com/Petchpsk/lifelog/assets/122765788/56e99457-da8b-42ba-bba4-29c566863833)
* สร้าง S3 bucket, API gateway และ Lambda function โดยใช้ CloudFormation

![t2 1](https://github.com/Petchpsk/lifelog/assets/122765788/fb456e7b-d4ef-459c-a6b3-290bc253df4b)
![t2 2](https://github.com/Petchpsk/lifelog/assets/122765788/884c27ed-9644-463e-8f33-d1c8a3acefd3)
![t2 3](https://github.com/Petchpsk/lifelog/assets/122765788/c1f15334-7701-4552-987c-b49d9aefa908)
![t2 4](https://github.com/Petchpsk/lifelog/assets/122765788/789cdb1c-53c5-4757-9135-4a7b4d735c20)
* S3 bucket ที่สร้างขึ้นมา

![Capture1](https://github.com/Petchpsk/lifelog/assets/122765788/e51e925b-6512-45a3-b457-6ffe5aca64cb)
* ตามเวลาที่กำหนด esp32-cam ทำการถ่ายรูปและส่งไปที่ endpoint ที่กำหนดไว้

![t2 5](https://github.com/Petchpsk/lifelog/assets/122765788/333a23bd-56c8-416c-ad1c-2846572803d0)
* จัดเก็บรูปที่ตั้งเวลาถ่ายจาก esp32-cam ใน S3 bucket
