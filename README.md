# RFQ EV (Estimate) Workflow

---

## ภาพรวมผู้เกี่ยวข้อง (Swimlanes)

| ลำดับ | Role |
|-------|------|
| 1 | Sales |
| 2 | Creator Estimate PE |
| 3 | PE Checker |
| 4 | Creator Packing Concept |
| 5 | Packing Checker |
| 6 | Creator Estimate Paint |
| 7 | Paint Checker |
| 8 | Approval Process |
| 9 | SC (Sourcing) — RFQ Estimate SC |
| 10 | Account — Cost Per Unit |
| 11 | Pricing — RFQ Quotation |

---

## ขั้นตอนการทำงาน

### 1. เริ่มต้น — Sales

- รับข้อมูล RFQ Information → **Status Doc: Requested**
- ตรวจสอบว่ามีข้อมูลเพียงพอหรือไม่
  - ❌ ไม่พอ → กลับไปรอข้อมูลเพิ่มเติม → **Status Doc: Requested**
  - ✅ พอ → กด Change Status → **Status Doc: InProgress**
- ส่งต่อให้ Creator Estimate PE (Process PE)

---

### 2. Creator Estimate PE

- PE ดึงรายการ Part → **Status Doc: PendingPE**
- เพิ่ม PE ต่อรายการ Part → **Status Doc: RequestedPE**
- PE ระบุให้ทำ Packing หรือ Paint
- PE กรอกข้อมูล Process / Machine / Material / Component → **Status Doc: RequestedPE**
- ส่งให้ PE Checker ตรวจสอบ (Process PE)

> **หมายเหตุ:** เมื่อ PE เพิ่มข้อมูล ระบบจะตั้งราคาเริ่มต้นไว้ที่ **9,999** เสมอ

---

### 3. PE Checker

- ตรวจสอบความถูกต้อง
  - ❌ ไม่ผ่าน → ส่งกลับ Creator PE → **Status Doc: ReturnedByPEChecker**
  - ✅ ผ่าน → ส่งต่อ → **Status Doc: RequestedCheckedPE**
- K.ปราโมทย์ กดอนุมัติ → **Status Doc: WaitApprovePE**

---

### 4. Creator Packing Concept

- รับงาน Process Packing
- กรอก Packing หลัก → **Status Doc: RequestedPE** | **Pack Status: PendingPack**
- กรอกข้อมูล Packing → **Pack Status: RequestedPack**
- ดึงทรัพยากร & อัปโหลดงาน → **Pack Status: RequestedPack**
- ส่งให้ Packing Checker

---

### 5. Packing Checker

- ตรวจสอบ Packing Concept
  - ❌ ไม่ผ่าน → ส่งกลับ Creator Packing → **Pack Status: ReturnedByPackChecker**
  - ✅ ผ่าน → **Status Doc: RequestedPE** | **Pack Status: RequestedCheckedPack**
- K.เลิศชัย กดอนุมัติ → **Pack Status: WaitApprovePack**
- K.เลิศชัย อนุมัติสุดท้าย → **Pack Status: ApprovedPack**

---

### 6. Creator Estimate Paint

- รับงาน Process Paint
- กรอก Paint หลัก → **Status Doc: RequestedPE** | **Paint Status: PendingPaint**
- กรอกข้อมูล Painting → **Paint Status: RequestedPaint**
- ดึงทรัพยากร & อัปโหลดงาน → **Paint Status: RequestedPaint**
- ส่งให้ Paint Checker

---

### 7. Paint Checker

- ตรวจสอบ Paint Estimate
  - ❌ ไม่ผ่าน → ส่งกลับ Creator Paint → **Paint Status: RequestedByPaintChecker**
  - ✅ ผ่าน → **Status Doc: RequestedCheckedPaint**
- K.สุพัฒน์ กดอนุมัติ → **Paint Status: WaitApprovePaint**
- K.สุพัฒน์ อนุมัติสุดท้าย → **Paint Status: ApprovedPaint**

---

### 8. Approval Process (ขั้นตอนสุดท้ายของ PE)

```
ตรวจสอบว่ามี Process อื่นอีกไหม?
├── Yes → วนกลับไปทำ Process ถัดไป
└── No  → สิ้นสุด Process ทั้งหมด → ดำเนินการ Approve
```

- ตรวจสอบว่าเป็น Process Paint หรือไม่
  - ✅ มี Process Paint → **K.กานต์ + K.ภูมิพัฒน์** อนุมัติ
  - ❌ ไม่มี Process Paint → **K.กานต์** อนุมัติ
- ตรวจสอบรอบสุดท้าย
  - ❌ Reject → วนกลับตรวจอีกครั้ง
  - ✅ อนุมัติ → **Status Doc: ApprovedPE** ✅

---

### 9. SC (Sourcing) — RFQ Estimate SC

> เริ่มทำงานได้เมื่อ **Status Doc: ApprovedPE** เท่านั้น

- SC รับ Process ที่ PE สร้างไว้ (ราคาเริ่มต้นทุก Process = **9,999**)
- SC แก้ไขและกรอกราคาในแต่ละส่วนให้ถูกต้อง
- ตรวจสอบความถูกต้องของข้อมูล
- SC ส่งอนุมัติ → ผู้อนุมัติ: **คุณอุษา**
  - ❌ ไม่ผ่าน → แก้ไขและส่งใหม่
  - ✅ ผ่าน → **Status Doc: ApprovedSC** ✅

---

### 10. Account — Cost Per Unit

> เริ่มทำงานได้เมื่อ **Status Doc: ApprovedSC** เท่านั้น

#### 10.1 การสร้างเอกสาร

- เลือกข้อมูล Estimate ที่มีสถานะ **ApprovedSC**
- เลือก Machine Rate และ Confirm ข้อมูล
- ระบบ Generate ต้นทุนเริ่มต้นที่ **Revision 000**

#### 10.2 การจัดการ Revision

| การดำเนินการ | รายละเอียด |
|---|---|
| **New Revision (Rate เดิม)** | Clone ข้อมูลจาก Revision ก่อนหน้า โดยใช้ Rate เดิม |
| **New Revision (Rate ใหม่)** | Clone ข้อมูลจาก Revision ก่อนหน้า และให้ผู้ใช้เลือก Rate ใหม่เอง |
| **Cancel Revision** | ปรับสถานะ Rev เป็น Cancel ได้ และสามารถ Copy เป็น Rev ถัดไปได้ |
| **ส่งอนุมัติ** | ส่งอนุมัติแยกตาม Revision เมื่ออนุมัติแล้วจึงสร้าง Quotation ต่อได้ |
| **ย้อนกลับ** | กลับไปยังหน่วยงานก่อนหน้าและเคลียร์เอกสาร Cost Per Unit ทั้งหมด |

#### 10.3 โครงสร้างต้นทุนใน Cost Per Unit

##### A. Raw Material Cost

**A1 — Raw Materials**

| ช่อง | แก้ไขได้ | หมายเหตุ |
|------|----------|----------|
| Description (Process, Detail, Part No., Part Name) | ❌ | ดึงจาก Cost Per Unit ประเภท Material, Material Special, Color Master Batch |
| Condition (Control / Not Control) | ❌ | ดึงจาก Information |
| Materials Timing | ✅ | |
| Gross Weight (Kg.) | ❌ | ดึงจาก PE Estimate |
| Net Weight (Kg.) | ❌ | ดึงจาก PE Estimate |
| Cost (Baht) | ❌ | ดึงราคาจาก Sourcing |
| Markup% | ✅ | |
| Cost With Markup | ❌ | `Cost + (Cost x Markup%)` |
| Pricing Judge Cost | ✅ (Pricing) | ดึงจาก Cost With Markup |
| %Use Material | ❌ | ดึงจาก Cost Per Unit |
| Quantity (Unit) | ✅ | |
| Actual Cost (Baht) | ❌ | `(Net Weight x Pricing Judge Cost x Quantity) x %Use Material` *กรณี Material Special ใช้ Gross Weight |
| RM Loss% | ❌ | ดึงจาก Cost Per Unit |
| Loss | ❌ | `Actual Cost x RM Loss%` |
| Amount (Baht/Pcs.) | ❌ | `Actual Cost + Loss` |
| **Total** | ❌ | รวม Amount ทั้งหมด |

**A2 — Raw Materials for Painting Process**

| ช่อง | แก้ไขได้ | หมายเหตุ |
|------|----------|----------|
| Description | ❌ | ดึงจาก Estimate Painting |
| Condition | ❌ | ดึงจาก Information |
| Materials Timing | ✅ | |
| Paint Consumption | ❌ | ดึงจาก Painting |
| %Markup Consumption | ✅ | |
| Paint Consumption With Markup (Kg.) | ❌ | `(Paint Consumption + (Paint Consumption x %Markup)) / 1000` |
| Cost (Baht) | ❌ | ดึงราคาจาก Sourcing |
| Markup% | ✅ | |
| Cost With Markup | ❌ | `Cost + (Cost x Markup%)` |
| Pricing Judge Cost | ✅ (Pricing) | |
| Quantity (Unit) | ✅ | |
| Actual Cost (Baht) | ❌ | `(Paint Consumption With Markup x Pricing Judge Cost) x Quantity` |
| %Loss | ✅ (Pricing) | ดึงจาก Cost Per Unit |
| Loss | ❌ | `Actual Cost x %Loss` |
| Amount (Baht/Pcs.) | ❌ | `Actual Cost + Loss` |
| **Total** | ❌ | รวม Amount ทั้งหมด |
| **Total All (A1+A2)** | ❌ | รวม Total Raw Material + Total Materials Painting |

---

##### B. Component Parts Cost

| ช่อง | แก้ไขได้ | หมายเหตุ |
|------|----------|----------|
| Description | ❌ | ดึงจาก Cost Per Unit ประเภท Component |
| Condition | ❌ | ดึงจาก Information |
| Cost (Baht) | ❌ | ดึงราคาจาก Sourcing |
| Markup% | ✅ | |
| Cost With Markup | ❌ | `Cost + (Cost x Markup%)` |
| Pricing Judge Cost | ✅ (Pricing) | |
| Quantity (Unit) | ✅ | ดึงจาก Qty Of Use |
| Actual Cost (Baht) | ❌ | `Pricing Judge Cost x Quantity` |
| Amount (Baht/Pcs.) | ❌ | ดึงจาก Actual Cost |
| **Total** | ❌ | รวม Amount ทั้งหมด |

---

##### C. Processing Cost

**Process (MC Rate)**

| ช่อง | แก้ไขได้ | หมายเหตุ |
|------|----------|----------|
| Rate (Baht/Hr.) | ❌ | ดึงจาก Machine Size เทียบตาราง |
| Cost (Baht/Sec.) | ❌ | `(Machine Rate(Hr.) / 3600) x CT Per Part(Sec.)` |
| Markup% | ✅ | |
| Cost With Markup | ❌ | `Cost + (Cost x Markup%)` |
| Pricing Judge Cost | ✅ (Pricing) | |
| Quantity (Unit) | ✅ | |
| Actual Cost | ❌ | `Pricing Judge Cost x Quantity` |
| Amount (Baht/Pcs.) | ❌ | ดึงจาก Actual Cost |

**DL** — Rate Default: **150 Baht/Hr.**
`Cost = (Rate(Hr.) / 3600) x CT Per Part(Sec.) x Man Per Shot x Cavity`

**MC Robot**
`Rate = (((ค่าเครื่อง x 1.06) / 5) / 280) / 24`
`Cost = (Rate(Hr.) / 3600) x CT Per Part(Sec.)`

**Electric Machine Robot** — Rate Default: **35 Baht/Hr.**
`Cost = (Rate(Hr.) / 3600) x CT Per Part(Sec.)`

**DL (Sub line) Robot** — Rate Default: **35 Baht/Hr.**
`Cost = (Rate(Hr.) / 3600) x CT Per Part(Sec.)`

> ทุก Sub-topic มีช่อง Markup%, Cost With Markup, Pricing Judge Cost (✅ Pricing), Quantity (✅), Actual Cost (❌), Amount (❌)

| **Total (C)** | ❌ | รวม Amount Processing ทั้งหมด |

---

##### D. Packing Cost

| ช่อง | แก้ไขได้ | หมายเหตุ |
|------|----------|----------|
| Description | — | Topic Packing FG (วนรอบ หรือขายขาด) |
| Packing Type (Width, Length, Height) | ❌ | ดึงจาก Packing Concept |
| Packing Qty | ❌ | ดึงจาก Packing Concept |
| Cost (Baht) | ❌ | ดึงจาก Packing Concept (Sourcing กรอก) |
| Markup% | ✅ | |
| Cost With Markup | ❌ | `Cost + (Cost x Markup%)` |
| Pricing Judge Cost | ✅ (Pricing) | |
| Quantity SNP (Pcs./Box) | ❌ | ดึงจาก Packing Concept |
| Actual Cost (Baht) | ❌ | `มูลค่าซื้อใหม่ / Amortize Vol.` โดย มูลค่าซื้อใหม่ = Packing Qty x Cost With Markup |
| Amount (Baht/Pcs.) | ❌ | ดึงจาก Actual Cost |
| **Total** | ❌ | รวม Amount ทั้งหมด |

> `Amortize Vol. = Volume(Y) x Model Life - 1Y` *(กรณี Life 1–3 ปี ไม่ต้อง -1Y)*

---

##### E. Transportation Cost

> กรณีเลือก **Milk Run** → ไม่แสดงรายละเอียด Transportation

| ช่อง | แก้ไขได้ | หมายเหตุ |
|------|----------|----------|
| Description (ชื่อลูกค้า, Transport Option) | ❌ | |
| Qty (Pcs./Trip) | ❌ | ดึงจาก Cost Per Unit |
| Cost | ❌ | ดึงจาก Cost Per Unit |
| Markup% | ✅ | |
| Cost With Markup | ❌ | `Cost + (Cost x Markup%)` |
| Pricing Judge Cost | ✅ (Pricing) | |
| Actual Cost | ❌ | ดึงจาก Pricing Judge Cost |
| Amount (Baht/Pcs.) | ❌ | ดึงจาก Actual Cost |
| **Total** | ❌ | รวม Amount ทั้งหมด |

---

##### F. Mold Tooling & Testing Cost — Lump-Sum Payment

> ใช้กรณี Sales เลือก Information เป็น **Lump-Sum Payment**

**Mold Tooling**

| ช่อง | แก้ไขได้ | หมายเหตุ |
|------|----------|----------|
| Description (Type, Tooling Name, Part No., Part Name) | ❌ | |
| Cavity / Local / Import / Maker / Lead Time | ✅ (Pricing) | |
| Cost (Baht) | ❌ | ดึงจาก Sourcing |
| Profit% | ✅ | |
| Cost With Markup | ❌ | `Cost + (Cost x Profit%)` |
| Pricing Judge Cost | ✅ (Pricing) | |
| Quantity (Unit) | ✅ (Pricing) | |
| Actual Cost | ❌ | `Pricing Judge Cost x Quantity` |
| Amount (Baht/Pcs.) | ❌ | ดึงจาก Actual Cost |
| **Total Mold & Tooling** | ❌ | รวม Amount ทั้งหมด |

**Item Test** *(DV. + PV. Test + Jig & Fixture + Test Period)*

| ช่อง | แก้ไขได้ | หมายเหตุ |
|------|----------|----------|
| Description (Type, Testing, Part No., Part Name) | ❌ | |
| Local / Import / Maker / Lead Time | ✅ (Pricing) | |
| Cost (Baht) | ❌ | ดึงจาก Sourcing |
| Profit% | ✅ | |
| Cost With Markup | ❌ | `Cost + (Cost x Profit%)` |
| Pricing Judge Cost | ✅ (Pricing) | |
| Quantity (Unit) | ✅ (Pricing) | |
| Actual Cost | ❌ | `Pricing Judge Cost x Quantity` |
| Amount (Baht/Pcs.) | ❌ | ดึงจาก Actual Cost |
| **Total Testing** | ❌ | รวม Amount ทั้งหมด |

---

##### G. Mold Tooling & Testing Cost — Amortize Payment

> ใช้กรณี Sales เลือก Information เป็น **Amortize Payment**

**Mold & Tooling**

| ช่อง | แก้ไขได้ | หมายเหตุ |
|------|----------|----------|
| Description | ❌ | |
| Cavity / Local / Import / Maker / Lead Time | ✅ (Pricing) | |
| Cost (Baht) | ❌ | ดึงจาก Sourcing |
| Profit% | ✅ | |
| Cost With Markup | ❌ | `Cost + (Cost x Profit%)` |
| Pricing Judge Cost | ✅ (Pricing) | |
| ปี / ดอกเบี้ย | ✅ (Pricing) | |
| เงินดาวน์ | — | Default **40%** |
| Total Price | ❌ | `Cost With Profit + Total ดอกเบี้ย` |
| Effective Rate | ❌ | `Total ดอกเบี้ย / Cost With Profit / ปี` |
| Volume Qty | ❌ | `Volume(Y) x Model Life` |
| Actual Cost (Baht/Pcs.) | ❌ | `Total Price / Volume Qty` |
| Amount (Baht/Pcs.) | ❌ | ดึงจาก Actual Cost |
| **Total Mold & Tooling** | ❌ | รวม Amount ทั้งหมด |

**ตารางดอกเบี้ย (Amortize)**

| ปี | ราคาจ่าย (Baht/Y) | คงเหลือ (Baht) | ดอกเบี้ย (Baht) |
|----|-------------------|----------------|-----------------|
| 0 | — | Cost With Profit | — |
| 1 | `Total x %เงินดาวน์` | `คงเหลือปี 0 - จ่ายปี 1` | `คงเหลือปี 0 x %ดอกเบี้ย` |
| 2 | `(Total - จ่ายปี 1) / (ปี - 1)` | `คงเหลือปี 1 - จ่ายปี 2` | `คงเหลือปี 1 x %ดอกเบี้ย` |
| 3+ | ดึงจากปีก่อนหน้า | คำนวณต่อเนื่อง | คำนวณต่อเนื่อง |
| **Total** | | | รวมดอกเบี้ยทุกปี |

**Testing** *(DV. + PV. Test + Jig & Fixture + Test Period)*

| ช่อง | แก้ไขได้ | หมายเหตุ |
|------|----------|----------|
| Cost (Baht) | ❌ | ดึงจาก Sourcing |
| Profit% | ✅ | |
| Cost With Markup | ❌ | `Cost + (Cost x Profit%)` |
| Pricing Judge Cost | ✅ (Pricing) | |
| Volume Qty | ❌ | `Volume(Y) x Model Life` |
| Actual Cost (Baht/Pcs.) | ❌ | `Total Price / Volume Qty` |
| Amount (Baht/Pcs.) | ❌ | ดึงจาก Actual Cost |
| **Total Testing** | ❌ | รวม Amount ทั้งหมด |
| Remark / Tool Payment | ✅ | กรอกได้หลายตัวอักษร |

---

##### Assessment (สรุปต้นทุนรวม)

| รายการ | ที่มา | แก้ไขได้ |
|--------|-------|----------|
| Raw Material Cost (A1) | Total A1 | ❌ |
| Raw Materials for Painting Cost (A2) | Total A2 | ❌ |
| Component Parts Cost (B) | Total B | ❌ |
| Processing Cost (C) | Total C | ❌ |
| Administration Cost | — | ✅ (กรอก % → คำนวณ Amount) |
| Profit Cost | — | ✅ (กรอก % → คำนวณ Amount) |
| Packing Cost (D) | Total D | ❌ |
| Transportation Cost (E) | Total E | ❌ |
| Payment Cost of Mold & Tooling (G) | Total Mold & Tooling G | ❌ |
| Payment Cost of Testing Amortize (G) | Total Testing G | ❌ |
| **Selling Price** | รวม Amount ทั้งหมด | ❌ |
| Starting Price Date | — | ✅ (กรอกวันที่) |
| Note | — | ✅ |

---

#### 10.4 ขั้นตอนการอนุมัติ Cost Per Unit

```
ส่งอนุมัติ By Revision
└── ✅ อนุมัติแล้ว → พร้อมสร้าง RFQ Quotation
```

---

### 11. Pricing — RFQ Quotation

> สร้างได้เมื่อ **Cost Per Unit Revision อนุมัติแล้ว** เท่านั้น
> RFQ ที่มีการสร้าง Cost Per Unit จะแสดงในระบบ **RFQ Quotation** ทั้งหมด

#### 11.1 เงื่อนไขการสร้าง Quotation

- สร้างตาม Revision ของ Cost Per Unit
- หากมี Option Volume → **แยก Quotation ตาม Volume** (เช่น 2 Volume = 2 ใบต่อ 1 Cost Revision)

#### 11.2 ส่วนหัวเอกสาร

| ช่อง | ที่มา | แก้ไขได้ |
|------|-------|----------|
| ชื่อลูกค้า / ผู้ติดต่อ | Information (Company Name / Contact Person + Position) | ❌ |
| Project Status / EO.No. / ECR.No. | — | ✅ |
| รูปภาพ | Estimate | ❌ |
| Model Name / Model Life / Part No. / Part Name / Volume | Sale Information | ❌ |
| Revision | Cost Per Unit | ❌ |

#### 11.3 โครงสร้างเอกสาร Quotation

| ส่วน | ที่มา |
|------|-------|
| **(A1) Raw Materials** | Cost Per Unit — RM (Material, Material Special, Color Master Batch) |
| **(A2) Raw Materials for Painting** | Cost Per Unit — Material Painting Cost + Paint Consumption |
| **(B) Component Parts Cost** | Cost Per Unit — Component |
| **(C) Processing Cost** | Cost Per Unit — Process (MC Rate), DL, MC Robot |
| **(D) Packing Cost** | Cost Per Unit — Packing FG |
| **(E) Transportation Cost** | Cost Per Unit — Transport (ไม่แสดงถ้าเลือก Milk Run) |
| **(F) Mold Tooling & Testing — Lump-Sum** | Cost Per Unit — กรณี Lump-Sum Payment |
| **(G) Mold Tooling & Testing — Amortize** | Cost Per Unit — กรณี Amortize Payment |

#### 11.4 ขั้นตอนการอนุมัติ Quotation

```
ผู้ทำเอกสาร (ฝ่าย Pricing)
  └── ผู้อนุมัติลำดับที่ 1 (Pricing Manager)
        └── ผู้อนุมัติลำดับที่ 2 (Chief Administration Office)
```

---

## Status Summary

| Stage | Status Doc | หมายเหตุ |
|-------|-----------|---------|
| เริ่มต้น | `Requested` | Sales รับ RFQ |
| กำลังดำเนินการ | `InProgress` | Sales กด Change Status |
| รอ PE | `PendingPE` / `RequestedPE` | Creator PE กรอกข้อมูล |
| PE ตรวจแล้ว | `RequestedCheckedPE` | PE Checker ผ่าน |
| รออนุมัติ PE | `WaitApprovePE` | K.Pramate อนุมัติ |
| Packing อนุมัติ | `ApprovedPack` | K.Lowechar อนุมัติ |
| Paint อนุมัติ | `ApprovedPaint` | K.Suphat อนุมัติ |
| PE อนุมัติแล้ว | `ApprovedPE` | Approval Process ผ่านทั้งหมด |
| SC อนุมัติแล้ว | `ApprovedSC` | คุณอุษา อนุมัติ |
| Cost Per Unit | `Revision 000+` | Account Generate ต้นทุน (แยก Revision) |
| Quotation | `Approved` | Chief Administration Office อนุมัติ |
