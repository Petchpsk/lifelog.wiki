### Task 10 ติดตั้ง Module sensor บน Shield ประหยัดไฟ

* ทำการนำ GPS module และ Temperature Sensor ที่ติดตั้งบน Esp32 

ไปติดตั้งบน Esp32s ที่ติดตั้งบนShield ประหยัดไฟ ซึ่งบน Shield ประหยัดไฟ ไม่มีขา IC2(GPIO22, GPIO21) ดังรูป  

![image](https://github.com/Petchpsk/lifelog/assets/123044662/417c8b92-07ea-43ae-b555-8f5f99ff3726)

จึงต้องทำการแก้ไขCode เพื่อเปลี่ยนขาให้สามารถใช้กับ Shield ประหยัดไฟได้ โดยเปลี่ยนเป็น GPIO23 และ GPIO19

![image](https://github.com/Petchpsk/lifelog/assets/123044662/f792856a-c598-43a2-aefe-9560956941b9)

![image](https://github.com/Petchpsk/lifelog/assets/123044662/31f385b5-7de0-441e-880c-7be617cc76e6)

![image](https://github.com/Petchpsk/lifelog/assets/123044662/e6565a4a-53a4-4998-810a-2e35905c8b96)

โดยปัจจุบัน มีmodele sensor สองตัวทำให้เหลือขา 1 ขาในแต่ละขาที่ใช้ทำให้สามารถต่อModule sensor ได้อีกหนึ่งตัว

อันนี้เป็นOutput ที่ได้

![image](https://github.com/Petchpsk/lifelog/assets/123044662/da227280-e4f3-4832-a37c-fc08c131cdb0)


