# นักสืบ Software Failure

ระบบที่เลือก: Microsoft 365 (Exchange Online) ล่มทั่วโลก พฤศจิกายน 2026

## 1 เกิดอะไรขึ้น

วันที่ 12 พฤศจิกายน 2026 เวลา 16:20 UTC ผู้ใช้ Microsoft 365 ทั่วโลกเริ่มเข้าเมลใน Outlook ไม่ได้ สาเหตุอยู่ที่ "networking gateway" ซึ่งเป็นเซิร์ฟเวอร์ด่านหน้าที่รับการเชื่อมต่อไปยัง Exchange Online และบริการอื่นของ Microsoft 365 เซิร์ฟเวอร์ค้างไม่ตอบสนอง ระบบกลับมาเป็นปกติเมื่อเวลา 16:10 UTC ของวันที่ 13 พฤศจิกายน รวมประมาณ 23 ชั่วโมง 50 นาที

## 2 ผลกระทบ

- จำนวนผู้ใช้ ผู้ใช้รายงานปัญหา Outlook บน Downdetector เกือบ 140,000 รายการ (นับจากจำนวนรายงาน)
- ผู้เดือดร้อน ผู้ใช้เมลและบริการที่พึ่ง Exchange Online เช่น Outlook, Copilot, ปฏิทินใน Teams, SharePoint ในสหรัฐอเมริกา ญี่ปุ่น สิงคโปร์ สหราชอาณาจักร ออสเตรเลีย อินเดีย จีน และไทย ศาลหลายประเทศประกาศว่าการสื่อสารอาจล่าช้า รัฐบาลญี่ปุ่นต้องใช้โทรศัพท์และแชตสำรอง ส่วนในสหราชอาณาจักร ศาล ตำรวจ โรงเรียน และ NHS รายงานว่าได้รับผลกระทบ
- ความเสียหายเป็นเงิน Microsoft Judson Althoff ซีอีโอธุรกิจเชิงพาณิชย์ของ Microsoft ประเมินว่ารายได้ Microsoft 365 Commercial Cloud หายไปเกือบ 500 ล้านดอลลาร์สหรัฐ (ช่วงต่ำสุดเกิน 200 ล้านดอลลาร์สหรัฐ) และ Microsoft จะชดเชยให้ลูกค้า

## 3 Error, Defect และ Failure

- Error : ไม่สามารถตรวจจับข้อผิดพลาดในการทำงานของระบบได้ในระหว่างที่ทดสอบในห้อง lab เนื่องจากใช้ hardware ที่ต่างจากของระบบจริงในการทดสอบ
- Defect : ภาระการทำงานที่สูงผิดปกติ" (Elevated load) ของระบบ, Server(networking gateway) ที่ประสิทธิภาพมากกว่าใน lab ได้รับผลกระทบจากการทำงานหนักเกินไปจนหยุดทำงาน
- Failure : ผู้ใช้ไม่สามารถใช้งานบริการในกลุ่ม Microsoft 365 ได้ โดยเฉพาะกับ Outlook ที่ใช้ในการรับ-ส่ง email

## 4 หลุดจากขั้นไหนของ V-Model

รอเขียน

## 5 การทดสอบระดับใดควรจับได้

รอเขียน

## แหล่งอ้างอิงและการใช้ AI
บีบีซีไทย. (2026, 13 พฤศจิกายน). ระบบไมโครซอฟท์ล่ม ส่งผลกระทบคนนับแสนทั่วโลก มีสาเหตุมาจากอะไร? https://www.bbc.com/thai/articles/cmn4ky7wkee3o <br>
Office Watch. (2026, 16 พฤศจิกายน). Microsoft 365 outage: what went wrong, in plain English. https://office-watch.com/2026/microsoft-365-outage-explained/ <br>
CNBC. (2026, 1 ธันวาคม). Microsoft Outlook outage could cost nearly $500 million in lost revenue, exec says. https://www.cnbc.com/2026/12/01/microsoft-outlook-outage-revenue-impact.html <br>