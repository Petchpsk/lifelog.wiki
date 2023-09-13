# Reporting Sprint #1

## Task 2 ติดตั้ง GPS module
* ทำการต่อGPS module เข้ากับ esp32 โดยต่อขาดังนี้


![image](https://github.com/Petchpsk/lifelog/assets/123044662/ba0226d4-e3bb-493d-b617-114249cf2994)


> และทดสอบการทำงานของGPS module โดย Output ที่ได้จะออกมาเป็นละติจูดกับลองติจูด

![image](https://github.com/Petchpsk/lifelog/assets/123044662/7492c1b5-7e8b-4142-8aca-00904e182b82)


## Task 3 ติดตั้ง Temperature Sensor
* ทำการต่อTemperature Sensor เข้ากับ esp32 โดยต่อขาดังนี้

![image](https://github.com/Petchpsk/lifelog/assets/123044662/79ec06b9-ed81-4d55-af73-88ca4a3d7e3b)

> และทดสอบการทำงานของTemperature Sensor โดย Output ที่ได้จะออกมาเป็นอุณหภูมิกับความชื้น

![image](https://github.com/Petchpsk/lifelog/assets/123044662/fc8f55f0-4063-4d5f-b017-d310833b6ccf)

## Task 5.1 ศึกษา UV Sensor Module
* ผลคือ UV Sensor Module มีขนาดเล็กเท่ากับ Temp & Huminity sensor และ pin ที่ต้องต่อมีเพียงพอจึงเหมาะสมกับดารนำมาใช้ร่วมกับ Project

## Task 5.2 ศึกษา PM2.5 dust sensor
* ผลคือ PM2.5 dust sensor มีขนาดใหญ่เกินไปทำให้ไม่เหมาะสมต่อการนำมาเป็น wearable device 

## Task 7 AWS IoT Core + S3
* ทำการเชื่อมการรับ Output ไปที่ IoT core  

![image](https://github.com/Petchpsk/lifelog/assets/123044662/817f1103-aaf3-4906-b12b-aa0a23db351a)

> ทำให้สามารถดูข้อมูลที่อ่านจาก Temperature module จากที่ไหนก็ได้

* และนำข้อมูลที่แสดงบน IoT core ไปเก็บไว้ใน AWS S3 bucket 

