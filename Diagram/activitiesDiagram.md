```mermaid
graph TD
    %% จุดเริ่มต้นของระบบ
    Start((เริ่มต้น)) --> Dashboard[หน้าสรุปภาพรวม Dashboard]
    Dashboard --> Choice{เลือกทำรายการ}

    %% 1. การบันทึกของเข้า (Stock In)
    Choice -->|1. บันทึกของเข้า| StockIn[ระบุข้อมูล: วันที่, ชื่อวัตถุดิบ, ปริมาณ, ราคา/ต้นทุน]
    StockIn --> SaveIn[บันทึกวัตถุดิบเข้าระบบ]
    SaveIn --> Calc[ระบบคำนวณ: ปริมาณคงเหลือ = ของเข้า - ของออก]

    %% 2. การบันทึกของออก (Stock Out)
    Choice -->|2. บันทึกของออก| StockOut[ระบุข้อมูล: วันที่, ชื่อวัตถุดิบ, ปริมาณที่ใช้]
    StockOut --> SaveOut[บันทึกการใช้งานหรือการขาย]
    SaveOut --> Calc

    %% 4. การดูข้อมูลย้อนหลัง (History)
    Choice -->|4. ดูประวัติย้อนหลัง| History[เลือกดูรายการของเข้า หรือ ของออก]
    History --> Filter{ต้องการกรองข้อมูล?}
    Filter -->|ใช่| Search[ค้นหาตามช่วงวันที่ หรือ ประเภทวัตถุดิบ]
    Filter -->|ไม่| ShowAll[แสดงรายการทั้งหมด]
    Search --> ShowAll
    ShowAll --> Calc

    %% การแสดงผลลัพธ์
    Calc --> Display[แสดงผล: ปริมาณคงเหลือ และ มูลค่าคงเหลือ]
    Display --> End((จบการทำงาน))

    %% สไตล์ของไดอะแกรม
    style Start fill:#f9f,stroke:#333,stroke-width:2px
    style End fill:#f9f,stroke:#333,stroke-width:2px
    style Dashboard fill:#bbf,stroke:#333,stroke-width:2px
```