# Check EDI Top World

เครื่องมือตรวจสอบเอกสารขาเข้าเรือก่อนจัดทำใบขนสินค้าขาเข้า (Thailand ocean import) —
เทียบ **MANIFEST** (รายงานจากสายเรือ, .xls/.xlsx หรือ PDF "CARGO MANIFEST") กับ **ENTER**
(จดหมาย AMENDMENT ของ Top World Logistics, .pdf) ทีละ B/L แล้วสร้างรายงาน `EDI.xlsx` แบบไฮไลต์สี
บอกจุดที่ต้องแก้ก่อนยื่นใบขน

> **ข้อจำกัด:** หน้าเว็บรองรับเฉพาะ **ENTER ฟอร์มของ Top World Logistics**
> ถ้าเจอฟอร์มของเจ้าอื่นหน้าเว็บจะแจ้งว่าไม่ใช่ฟอร์มของ Top World Logistics · ไฟล์ CNTRS ไม่นำมาเทียบ

## ใช้งานบนเว็บ (ไม่ต้องติดตั้ง)

- หน้าเว็บของ repo นี้: https://rattanao.github.io/Top-World/docs/
- เว็บรวม: https://rattanao.github.io/Check-MNF-Forwarder/#top-world (ดึงโค้ดจาก repo นี้ให้เองทุกชั่วโมง)

1. ลากไฟล์ **MANIFEST** (.xls/.xlsx หรือ PDF) และ **ENTER ของ Top World** มาวางพร้อมกัน (ใส่หลายไฟล์ ENTER ได้)
2. ใส่ SHED NO. ที่แจ้ง แล้วกด **ตรวจสอบ**
3. ดูผลบนหน้าเว็บ หรือกด **ดาวน์โหลด EDI.xlsx**

ไฟล์ถูกประมวลผลในเบราว์เซอร์ของผู้ใช้เท่านั้น ไม่มีการอัปโหลดไปที่ใด

โค้ดหน้าเว็บอยู่ที่ `docs/` (`index.html` + `core.js` — ฐานเดียวกับ Check EDI Orca ต่างกันที่ตัวอ่าน ENTER)

## ฟอร์ม ENTER ที่รองรับ

หน้าละ 1 B/L (หน้า ATTACHED SHEET ที่เป็นรูปภาพจะข้ามไป):

```
Top World Logistics (Thailand) Co., Ltd.                       AMENDMENT
MOTHER VESSEL : SAWASDEE XXXX V. 2612S     FEEDER VESSEL :
FROM  : SHANGHAI to BANGKOK                B/L NO. : HASLC01260000000
MARKS & NO.      PACKAGES      DESCRIPTION OF GOODS            G.W.            MEAS.
ABC              4 PALLET(S)   XXX POLYAMIDE                   3,118.240 KGS.  6.000 M3
0000000/20
STATUS    : "CFS/CFS"
CONSIGNEE : ABC CO.,LTD.
            **เร่งเปิดตู้เข้าโกดังด่วน**        <- ข้อความแจ้งของลูกค้า แสดงในหมายเหตุ
```

- ฟอร์มนี้**ไม่ระบุเลขตู้** → ช่อง CNTRS NO. (ENTER) แจ้งเตือนปกติ `(ไม่ระบุใน ENTER)` ทุก B/L
- `M3` ของ MEAS. อาจตกไปบรรทัดล่าง — ยังอ่านได้

## กฎการตรวจ

- แจ้งผลเฉพาะ B/L ที่มีใน ENTER (B/L อื่นของ MANIFEST ทั้งลำเรือไม่แสดง) · B/L ที่มีใน ENTER แต่ไม่มีใน MANIFEST = วิกฤต
- WOODEN CASE ≠ CASE
- SHED NO. ต้องตรงเลขที่แจ้งทุก B/L (ตรง = `-`) ยกเว้น LAOS = 0124
- STATUS: CY/CY, FCL, ลากตู้ = CY ; LCL, ขน = LCL ; CFS, เปิดตู้ = LCL/CFS
- MARKS / DESC เทียบเข้ม · DG / REEFER / TRANSIT พบฝั่งใดก็เตือน
- ช่องที่ ENTER กับ MANIFEST ตรงกันแสดง `-`
