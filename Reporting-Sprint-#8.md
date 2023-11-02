
## Task 5.3 Task 5.3 ติดตั้ง UV Sensor Module
* ติดตั้ง UV Sensor Module กับ ESP32-Cam

library ของตัว Grove - Sunlight Sensor ไม่รองรับการทำงานร่วมกับESP32 ทำให้ต้องมีการแก้ไข Library เพิ่มการ defined ESP32 เพื่อทำให้สามารถอ่านค่าจาก Grove - Sunlight Sensor ได้
![image](https://github.com/Petchpsk/lifelog/assets/123044662/c7f59b09-303c-466a-97a0-1b36bda88794)

ทำการทดสอบค่าที่อ่านได้จาก Module Sensor
![image](https://github.com/Petchpsk/lifelog/assets/123044662/3a0e8468-4b1e-4511-bbb3-fc8c00645f09)
โดยสามารถอ่านค่าได้ 3ค่าได้แก่
1. infrared light, unit in lm
2. visible light, unit in lm
3. UV index
