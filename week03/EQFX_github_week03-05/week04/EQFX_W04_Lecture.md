# สัปดาห์ที่ 2: ทำความสะอาดเสียงและควบคุมความดัง

*Noise Reduction, Dynamics and Loudness in Audacity 3.7*

**เอกสารประกอบการสอนแบบภาพบรรยาย — ชุดปฏิบัติการ EQ และ Effect ใน Audacity สำหรับผู้เริ่มต้น**

- ชุดการเรียนรู้ 3 สัปดาห์ · สัปดาห์ละ 3 ชั่วโมง · ไม่ต้องมีพื้นฐานมาก่อน
- อาจารย์ ดร.เขมวิทย์ จิตตะยโศธร
- สาขาวิชาวิทยาการมัลติมีเดียปัญญาประดิษฐ์ คณะเทคโนโลยีสารสนเทศ มหาวิทยาลัยราชภัฏร้อยเอ็ด

---

## แผนบริหารการสอนประจำสัปดาห์ที่ 2

| รายการ | รายละเอียด |
| --- | --- |
| ชุดการเรียนรู้ | EQ และ Effect ใน Audacity สำหรับผู้เริ่มต้น (3 สัปดาห์) |
| หัวข้อสัปดาห์นี้ | ลดเสียงรบกวน ตัดเสียงฮัม คุมความดังด้วย Compressor / Normalize / Loudness และทำ Fade |
| เวลาเรียน | 3 ชั่วโมง (180 นาที) แบบ Workshop |
| พื้นฐานที่ใช้ | สัปดาห์ที่ 1: การเลือกช่วง Plot Spectrum High-Pass Filter และ Filter Curve EQ |
| ไฟล์ฝึก | `voice_noisy.wav` (เสียงพูดที่มีเสียงฮัม เสียงซ่า เสียงครางต่ำ และระดับดัง-เบาไม่เท่ากัน) · `voice_clean.wav` · เสียงของนักศึกษาเอง |

### ผลลัพธ์การเรียนรู้ (ระดับ Bloom)

| LO | เมื่อจบสัปดาห์ นักศึกษาสามารถ… | ระดับ |
| --- | --- | --- |
| LO1 | บอกหน้าที่ของ Noise Reduction, Notch, Compressor, Limiter, Normalize, Loudness Normalization และ Fade ได้ | จำ |
| LO2 | อธิบายความต่างระหว่าง Amplify, Normalize และ Loudness Normalization และความหมายของ Threshold / Ratio ได้ | เข้าใจ |
| LO3 | ลดเสียงรบกวนด้วยขั้นตอน Get Noise Profile → Noise Reduction ได้ถูกต้อง | ประยุกต์ |
| LO4 | วินิจฉัยปัญหาของไฟล์เสียงพูดจากรูปคลื่นและสเปกตรัม แล้วจัดลำดับการแก้ได้ | วิเคราะห์ |
| LO5 | ประเมินว่าการลดเสียงรบกวนมากเกินไปจนเกิดเสียงแปลกปลอมหรือไม่ ด้วยการฟัง Residue และ A/B | ประเมิน |
| LO6 | สร้างไฟล์เสียงพูดพร้อมใช้งานที่ระดับความดังเป้าหมาย (−16 LUFS) ได้ | สร้างสรรค์ |

### ลำดับกิจกรรม (180 นาที)

| นาทีที่ | กิจกรรม | หัวข้อ |
| --- | --- | --- |
| 0–10 | เช็กความพร้อม 5 ข้อ ทบทวน EQ สัปดาห์ที่แล้ว | — |
| 10–35 | สาธิต: ปัญหา 4 แบบของเสียงพูด · ลำดับการแก้ · HPF / Notch · Noise Reduction | 2.1–2.4 |
| 35–55 | **Lab 2.1** วินิจฉัยเสียง | ใบงานท้ายบท |
| 55–95 | **Lab 2.2** ทำความสะอาดเสียง (Clean-up) | ใบงานท้ายบท |
| 95–105 | พัก |  |
| 105–130 | สาธิต: dBFS และ Clipping · Amplify / Normalize / Loudness · Compressor / Limiter · Fade | 2.5–2.8 |
| 130–165 | **Lab 2.3** คุมความดังและทำ Fade | ใบงานท้ายบท |
| 165–180 | ฟัง Before/After ของเพื่อน ส่งงาน แบบทดสอบท้ายบท | แบบทดสอบ |

## เช็กความพร้อมก่อนเรียน (5 ข้อ)

**1. ข้อใดเป็นเสียงรบกวนที่พบบ่อยในการบันทึกเสียงพูด**

- ก. เสียงเพลงประกอบที่ตั้งใจใส่
- ข. เสียงฮัมจากไฟฟ้าและเสียงซ่า
- ค. เสียงพูดของผู้บรรยาย
- ง. เสียงเอฟเฟกต์ที่สร้างเอง

**2. สัปดาห์ที่แล้ว เครื่องมือใดใช้ตัดเสียงครางต่ำ ๆ ออกจากเสียงพูด**

- ก. High-Pass Filter
- ข. Low-Pass Filter
- ค. Treble Boost
- ง. Telephone Preset

**3. ถ้ารูปคลื่นแตะขอบบน-ล่างจนแบนราบ แปลว่าอะไร**

- ก. เสียงเบาเกินไป
- ข. ไฟล์เป็นโมโน
- ค. เสียงดังเกินจนถูกตัดยอด (clipping)
- ง. เสียงมีเสียงก้อง

**4. การ Fade In คืออะไร**

- ก. ค่อย ๆ ลดเสียงจนเงียบ
- ข. ค่อย ๆ เพิ่มเสียงจากเงียบขึ้นมา
- ค. ตัดเสียงทิ้งทั้งหมด
- ง. เพิ่มเสียงสะท้อน

**5. ข้อใดเป็นวิธีที่ปลอดภัยก่อนแก้ไฟล์เสียงสำคัญ**

- ก. แก้ไฟล์ต้นฉบับทันทีแล้วบันทึกทับ
- ข. ลบไฟล์ต้นฉบับหลังเปิด
- ค. แปลงเป็น MP3 ก่อนแก้
- ง. ทำสำเนาไฟล์ต้นฉบับเก็บไว้

## บทที่ 2 ทำความสะอาดเสียงและควบคุมความดัง

### 2.1 เสียงพูดจริงมีปัญหาอะไรบ้าง

เสียงพูดที่อัดด้วยโทรศัพท์หรือไมโครโฟนราคาไม่แพงในห้องธรรมดา มักมีปัญหาซ้อนกันหลายอย่าง ภาพที่ 2.1 คือไฟล์ `voice_noisy.wav` ที่ทีม “คลังเสียงอีสานดิจิทัล” ได้รับมา ลองฟังแล้วดูตัวเลขสีแดงประกอบ

<p align="center"><img src="images/ann_w2_voice_noisy.png" alt="ภาพที่ 2.1 ไฟล์ voice_noisy.wav และปัญหา 4 จุด (อธิบายในตารางที่ 2.1)" width="760"></p>

<p align="center"><b>ภาพที่ 2.1 ไฟล์ voice_noisy.wav และปัญหา 4 จุด (อธิบายในตารางที่ 2.1)</b></p>

| หมายเลข | สิ่งที่เห็น/ได้ยิน | ชื่อปัญหา | เครื่องมือหลัก |
| --- | --- | --- | --- |
| 1 | ช่วงที่ไม่มีคนพูด แต่รูปคลื่นไม่เป็นเส้นตรง ได้ยินเสียงฮึ่ม + ซ่า | เสียงรบกวนพื้นหลัง (noise floor) | High-Pass, Notch, Noise Reduction |
| 2 | ช่วงนี้รูปคลื่นสูงเกือบเต็มกรอบ | พูดดังเกิน / เสี่ยงเสียงแตก | Compressor, Limiter |
| 3 | รูปคลื่นเตี้ยมาก แทบไม่ได้ยิน | พูดเบาเกิน | Compressor + Make-up gain |
| 4 | เสียงฮัมต่ำ ๆ และเสียงซ่าอยู่ตลอดไฟล์ รวมทั้งใต้เสียงพูด | ฮัม 50 Hz + ซ่า | Notch 50 Hz, Noise Reduction |

### 2.2 ลำดับการแก้ที่แนะนำ

ลำดับมีผล เช่น ถ้าใช้ Compressor ก่อนลดเสียงรบกวน เสียงรบกวนช่วงเงียบจะถูกดึงให้ดังขึ้นพร้อมกับเสียงเบา ทำให้ลดยากขึ้น ลำดับที่ใช้ในบทนี้แสดงในภาพที่ 2.2

<p align="center"><img src="images/d2_chain.png" alt="ภาพที่ 2.2 ลำดับการทำความสะอาดเสียงพูด (Voice clean-up chain)" width="760"></p>

<p align="center"><b>ภาพที่ 2.2 ลำดับการทำความสะอาดเสียงพูด (Voice clean-up chain)</b></p>

> [!TIP]
> **💡 กฎความปลอดภัยของไฟล์**
>
> เก็บไฟล์ต้นฉบับไว้เสมอ · ทำทีละขั้นแล้วฟังผล · ถ้าไม่ดีให้ Ctrl+Z · จดค่าที่ใช้ในตารางของ Lab เพื่อทำซ้ำได้

### 2.3 ตัดเสียงต่ำที่ไม่ต้องการ: High-Pass และ Notch

เริ่มจากสิ่งที่ง่ายและได้ผลมาก: เสียงพูดแทบไม่มีพลังงานที่สำคัญต่ำกว่า 80 Hz การตัดด้วย **High-Pass Filter 80 Hz (Roll-off 12 dB)** จึงช่วยลบเสียงครางต่ำ ลมปะทะ และเสียงเคาะโต๊ะได้ทันที (ทบทวนหัวข้อ 1.7.2)

ต่อมาดูสเปกตรัมของ “ช่วงที่มีแต่เสียงรบกวน” (ภาพที่ 2.3) จะเห็นยอดแหลมที่ 50 Hz และ 150 Hz ซึ่งเป็นเสียงฮัมจากระบบไฟฟ้า 50 Hz และฮาร์มอนิกของมัน

<p align="center"><img src="images/w2_select_noise.png" alt="ภาพที่ 2.3 เลือกเฉพาะช่วงต้นไฟล์ (0.1–1.3 วินาที) ที่ไม่มีเสียงพูด" width="760"></p>

<p align="center"><b>ภาพที่ 2.3 เลือกเฉพาะช่วงต้นไฟล์ (0.1–1.3 วินาที) ที่ไม่มีเสียงพูด</b></p>

<p align="center"><img src="images/w2_spec_noise.png" alt="ภาพที่ 2.4 Plot Spectrum ของช่วงเสียงรบกวน — ยอดแหลมด้านซ้ายคือเสียงฮัม" width="760"></p>

<p align="center"><b>ภาพที่ 2.4 Plot Spectrum ของช่วงเสียงรบกวน — ยอดแหลมด้านซ้ายคือเสียงฮัม</b></p>

> **🖱️ ลองทำตาม**
>
> 1. Ctrl+A เลือกทั้งไฟล์ → **Effect → EQ and Filters → High-Pass Filter…** ตั้ง Frequency = 80, Roll-off = 12 dB → Preview → Apply
> 2. เปิด **Effect → EQ and Filters → Notch Filter…** เปลี่ยน Frequency จาก 60 เป็น **50** และ Q = 10 → Apply
> 3. (ถ้ายังได้ยินฮัม) ทำ Notch ซ้ำที่ **150** Hz
> 4. เลือกช่วงเงียบช่วงเดิมแล้ว Plot Spectrum อีกครั้ง ยอด 50 Hz ควรหายไป

### 2.4 Noise Reduction — ลดเสียงซ่าแบบ 2 ขั้นตอน

Noise Reduction ทำงานเหมือนการ “จำหน้าคนร้าย” — ขั้นที่ 1 ให้โปรแกรมฟังช่วงที่มีแต่เสียงรบกวนเพื่อจำลักษณะความถี่ (Noise Profile) ขั้นที่ 2 โปรแกรมจะกดเสียงทุกส่วนของไฟล์ที่ “หน้าตาเหมือน” เสียงรบกวนนั้น (ภาพที่ 2.5)

<p align="center"><img src="images/d2_noise_concept.png" alt="ภาพที่ 2.5 แนวคิดของ Noise Reduction" width="760"></p>

<p align="center"><b>ภาพที่ 2.5 แนวคิดของ Noise Reduction</b></p>

<p align="center"><img src="images/sub_noise.png" alt="ภาพที่ 2.6 เมนู Effect → Noise Removal and Repair" width="560"></p>

<p align="center"><b>ภาพที่ 2.6 เมนู Effect → Noise Removal and Repair</b></p>

#### ขั้นที่ 1 เก็บ Noise Profile

> **🖱️ ลองทำตาม: ขั้นที่ 1**
>
> 1. เลือกช่วงที่ **มีแต่เสียงรบกวน** อย่างน้อย 1 วินาที (ภาพที่ 2.3) — ห้ามมีเสียงพูดปน
> 2. เปิด **Effect → Noise Removal and Repair → Noise Reduction…**
> 3. กดปุ่ม **Get Noise Profile** หน้าต่างจะปิดเอง (ยังไม่มีอะไรเปลี่ยน — ถูกต้องแล้ว)

#### ขั้นที่ 2 ลดเสียงรบกวนทั้งไฟล์

<p align="center"><img src="images/ann_w2_nr_settings.png" alt="ภาพที่ 2.7 หน้าต่าง Noise Reduction (ตั้ง Noise reduction = 12 dB)" width="491"></p>

<p align="center"><b>ภาพที่ 2.7 หน้าต่าง Noise Reduction (ตั้ง Noise reduction = 12 dB)</b></p>

| หมายเลข | ส่วนประกอบ | ความหมายและค่าเริ่มต้นแนะนำ |
| --- | --- | --- |
| 1 | Step 1 | คำอธิบายขั้นที่ 1 |
| 2 | Get Noise Profile | เก็บลักษณะเสียงรบกวนจากช่วงที่เลือก |
| 3 | Step 2 | ตั้งค่าแล้วกด OK (หรือ Enter) เพื่อลดเสียงรบกวนในช่วงที่เลือก |
| 4 | Noise reduction (dB) | ลดเสียงรบกวนลงกี่ dB — ค่าเริ่มต้น 6 · แนะนำเริ่ม **10–12** · มากไปเสียงพูดจะเหมือนอยู่ใต้น้ำ |
| 5 | Sensitivity | ความไวในการตัดสินว่าอะไรคือเสียงรบกวน — ค่าเริ่มต้น 6.00 · สูงไปจะกินเสียงพูด |
| 6 | Frequency smoothing (bands) | ทำให้การลดนุ่มนวลขึ้น ลดเสียงวิ้ง ๆ แปลก ๆ — แนะนำ 3–6 |
| — | Noise: Reduce / Residue | Reduce = ฟังผลลัพธ์ · **Residue = ฟังเฉพาะสิ่งที่ถูกลบ** ถ้าได้ยินคำพูดชัดใน Residue แปลว่าลดมากเกิน |

> **🖱️ ลองทำตาม: ขั้นที่ 2**
>
> 1. กด Ctrl+A เลือกทั้งไฟล์
> 2. เปิด Noise Reduction อีกครั้ง (ไม่ต้องกด Get Noise Profile ซ้ำ)
> 3. ตั้ง Noise reduction = 12 · Sensitivity = 6 · Frequency smoothing = 6
> 4. เลือก **Residue** แล้ว Preview — ควรได้ยินแต่เสียงซ่า ไม่มีคำพูด
> 5. กลับเป็น **Reduce** แล้ว Preview → กด OK

<p align="center"><img src="images/w2_nr_compare.png" alt="ภาพที่ 2.8 ก่อน (บน) และหลัง (ล่าง) Noise Reduction — ช่วงเงียบเกือบเป็นเส้นตรง" width="760"></p>

<p align="center"><b>ภาพที่ 2.8 ก่อน (บน) และหลัง (ล่าง) Noise Reduction — ช่วงเงียบเกือบเป็นเส้นตรง</b></p>

> [!WARNING]
> **⚠️ อาการลดเสียงรบกวนมากเกิน**
>
> เสียงพูดเหมือนพูดในขวด/ใต้น้ำ มีเสียงวิ้ง ๆ เหมือนหุ่นยนต์ (เรียกว่า artifacts) หรือคำท้ายประโยคหาย
>
> แก้โดย Ctrl+Z แล้วลด Noise reduction ลง หรือเพิ่ม Frequency smoothing · ทำสองรอบเบา ๆ (รอบละ 6–8 dB) มักดีกว่าหนึ่งรอบแรง ๆ

#### Noise Gate (ทางเลือก)

Noise Gate ทำงานต่างจาก Noise Reduction — มัน “ปิดประตู” ลดเสียงลงเฉพาะช่วงที่เบากว่า **Gate threshold** (เช่น −40 dB) ใช้ทำให้ช่วงเงียบระหว่างประโยคเงียบสนิท แต่ไม่ช่วยเสียงรบกวนที่อยู่ใต้เสียงพูด

<p align="center"><img src="images/fx_noisegate.png" alt="ภาพที่ 2.9 Noise Gate — Gate threshold, Level reduction, Attack, Hold, Decay" width="524"></p>

<p align="center"><b>ภาพที่ 2.9 Noise Gate — Gate threshold, Level reduction, Attack, Hold, Decay</b></p>

### 2.5 ความดังในโลกดิจิทัล: dBFS และ Clipping

ในโปรแกรมเสียง ระดับวัดเป็น **dBFS** (เดซิเบลเทียบกับค่าสูงสุดของระบบ) **0 dBFS คือเพดาน** ค่าอื่นจึงติดลบเสมอ ถ้าเสียงพยายามดังเกินเพดาน ยอดคลื่นจะถูกตัดแบน (clipping) ได้ยินเป็นเสียงแตกพร่า และ **ลดเสียงภายหลังก็แก้ไม่ได้** เพราะข้อมูลส่วนยอดหายไปแล้ว

<p align="center"><img src="images/d2_clip.png" alt="ภาพที่ 2.10 รูปคลื่นปกติ (เส้นประ) กับรูปคลื่นที่ถูกตัดยอด (เส้นแดง)" width="760"></p>

<p align="center"><b>ภาพที่ 2.10 รูปคลื่นปกติ (เส้นประ) กับรูปคลื่นที่ถูกตัดยอด (เส้นแดง)</b></p>

เปิด **View → Show Clipping in Waveform** แล้ว Audacity จะแสดงตำแหน่งที่ถูกตัดยอดเป็นเส้นสีแดง (ภาพที่ 2.11)

<p align="center"><img src="images/w2_clipping.png" alt="ภาพที่ 2.11 เส้นสีแดงคือจุดที่ถูกตัดยอด หลังใช้ Amplify แรงเกินพร้อมติ๊ก Allow clipping" width="760"></p>

<p align="center"><b>ภาพที่ 2.11 เส้นสีแดงคือจุดที่ถูกตัดยอด หลังใช้ Amplify แรงเกินพร้อมติ๊ก Allow clipping</b></p>

### 2.6 ปรับความดังทั้งไฟล์: Amplify · Normalize · Loudness Normalization

<p align="center"><img src="images/sub_vol.png" alt="ภาพที่ 2.12 เมนู Effect → Volume and Compression" width="560"></p>

<p align="center"><b>ภาพที่ 2.12 เมนู Effect → Volume and Compression</b></p>

| เครื่องมือ | ทำงานอย่างไร | ใช้เมื่อ |
| --- | --- | --- |
| Amplify | เพิ่ม/ลดทั้งช่วงที่เลือกเท่ากันทุกจุด (เป็น dB) ค่าเริ่มต้นจะคำนวณให้ยอดสูงสุดพอดี 0 dB | ปรับง่าย ๆ ทีละช่วง |
| Normalize | ปรับให้ **ยอดสูงสุด** เท่าค่าที่ตั้ง (ค่าเริ่มต้น −1.0 dB) และลบ DC offset | เตรียมไฟล์ให้ยอดสม่ำเสมอ ไม่เกินเพดาน |
| Loudness Normalization | ปรับให้ **ความดังที่หูรับรู้ (LUFS)** เท่าเป้าหมาย ค่าเริ่มต้น −23 LUFS | ส่งงานตามมาตรฐานแพลตฟอร์ม |

<p align="center"><img src="images/d2_amp_norm.png" alt="ภาพที่ 2.13 ตัวอย่างสมมติ: Peak และ LUFS หลังใช้แต่ละวิธี" width="760"></p>

<p align="center"><b>ภาพที่ 2.13 ตัวอย่างสมมติ: Peak และ LUFS หลังใช้แต่ละวิธี</b></p>

<p align="center"><img src="images/fx_amplify.png" alt="ภาพที่ 2.14 Amplify — อย่าติ๊ก Allow clipping เว้นแต่ตั้งใจ" width="302"></p>

<p align="center"><b>ภาพที่ 2.14 Amplify — อย่าติ๊ก Allow clipping เว้นแต่ตั้งใจ</b></p>

<p align="center"><img src="images/fx_normalize.png" alt="ภาพที่ 2.15 Normalize — Remove DC offset และ Normalize peak amplitude to −1.0 dB" width="337"></p>

<p align="center"><b>ภาพที่ 2.15 Normalize — Remove DC offset และ Normalize peak amplitude to −1.0 dB</b></p>

<p align="center"><img src="images/fx_loudnorm.png" alt="ภาพที่ 2.16 Loudness Normalization — perceived loudness ที่ −23 LUFS (ค่าเริ่มต้น)" width="404"></p>

<p align="center"><b>ภาพที่ 2.16 Loudness Normalization — perceived loudness ที่ −23 LUFS (ค่าเริ่มต้น)</b></p>

| ปลายทาง | เป้าหมายโดยประมาณ |
| --- | --- |
| พอดแคสต์ (Apple Podcasts และอุตสาหกรรมพอดแคสต์ส่วนใหญ่) | −16 LUFS |
| YouTube / Spotify (เพลง) | ประมาณ −14 LUFS |
| โทรทัศน์ตามมาตรฐาน EBU R128 | −23 LUFS (ค่าเริ่มต้นของ Audacity) |

### 2.7 Compressor — ทำให้เสียงดังกับเสียงเบาใกล้กันขึ้น

Compressor เหมือน “ผู้ช่วยหมุนปุ่มเสียงอัตโนมัติ” เมื่อเสียงดังเกินเส้นที่กำหนด (**Threshold**) มันจะกดลงตามอัตราส่วน (**Ratio**) แล้วเราค่อยยกทั้งไฟล์ขึ้นด้วย **Make-up gain** ผลคือเสียงเบาฟังชัดขึ้น เสียงดังไม่ตะโกนเกิน (ภาพที่ 2.17–2.18)

<p align="center"><img src="images/d2_comp_curve.png" alt="ภาพที่ 2.17 กราฟ Compressor: Threshold −30 dB, Ratio 4:1, Make-up 8 dB" width="760"></p>

<p align="center"><b>ภาพที่ 2.17 กราฟ Compressor: Threshold −30 dB, Ratio 4:1, Make-up 8 dB</b></p>

<p align="center"><img src="images/d2_comp_time.png" alt="ภาพที่ 2.18 ระดับเสียงตามเวลา ก่อนและหลัง Compressor" width="760"></p>

<p align="center"><b>ภาพที่ 2.18 ระดับเสียงตามเวลา ก่อนและหลัง Compressor</b></p>

<p align="center"><img src="images/ann_fx_compressor_set.png" alt="ภาพที่ 2.19 Compressor ของ Audacity 3.7 (กราฟด้านขวาแสดงเส้นการบีบอัด)" width="571"></p>

<p align="center"><b>ภาพที่ 2.19 Compressor ของ Audacity 3.7 (กราฟด้านขวาแสดงเส้นการบีบอัด)</b></p>

| หมายเลข | ค่า | ความหมาย | แนะนำสำหรับเสียงพูด |
| --- | --- | --- | --- |
| 1 | Threshold (dB) | เส้นที่เริ่มกด เสียงที่ดังกว่านี้จะถูกบีบ (ค่าเริ่มต้น −10) | −30 ถึง −20 |
| 2 | Make-up gain (dB) | ยกทั้งไฟล์หลังบีบ เพื่อชดเชยความดังที่หายไป (ค่าเริ่มต้น 0) | +4 ถึง +8 |
| 3 | Knee width (dB) | ความนุ่มนวลรอบ Threshold ค่ามาก = เริ่มกดแบบค่อยเป็นค่อยไป (ค่าเริ่มต้น 5) | 5 |
| 4 | Ratio | อัตราการบีบ 4 = เกิน 4 dB ออกมาเกินแค่ 1 dB (ค่าเริ่มต้น 10) | 3–4 |
| 5 | Attack (ms) | เร็วแค่ไหนที่เริ่มกดเมื่อเสียงดังเกิน (ค่าเริ่มต้น 30) | 10–30 |
| 6 | Release (ms) | นานแค่ไหนที่ปล่อยเมื่อเสียงเบาลง (ค่าเริ่มต้น 150) | 100–200 |
| 7 | กราฟ | แสดงเส้นการบีบอัดตามค่าที่ตั้ง ใช้ตรวจด้วยตา | — |

<p align="center"><img src="images/w2_voice_after_comp.png" alt="ภาพที่ 2.20 หลังลดเสียงรบกวน + High-Pass + Compressor — ช่วงตะโกนเตี้ยลง ช่วงพูดเบาสูงขึ้น" width="760"></p>

<p align="center"><b>ภาพที่ 2.20 หลังลดเสียงรบกวน + High-Pass + Compressor — ช่วงตะโกนเตี้ยลง ช่วงพูดเบาสูงขึ้น</b></p>

#### Limiter — เพดานกันเสียงแตก

Limiter คือ Compressor ที่ Ratio สูงมาก ใช้เป็น “เพดาน” ขั้นสุดท้ายไม่ให้ยอดเสียงเกินค่าที่ตั้ง (Make-up target ค่าเริ่มต้น −1 dB) เหมาะใช้หลัง Compressor หรือหลังเพิ่มความดัง

<p align="center"><img src="images/fx_limiter.png" alt="ภาพที่ 2.21 Limiter — Threshold, Make-up target, Knee, Lookahead, Release" width="364"></p>

<p align="center"><b>ภาพที่ 2.21 Limiter — Threshold, Make-up target, Knee, Lookahead, Release</b></p>

### 2.8 Fade — เข้าและออกอย่างนุ่มนวล

<p align="center"><img src="images/sub_fade.png" alt="ภาพที่ 2.22 เมนู Effect → Fading" width="560"></p>

<p align="center"><b>ภาพที่ 2.22 เมนู Effect → Fading</b></p>

> **🖱️ ลองทำตาม**
>
> 1. เลือกช่วง 1–3 วินาทีแรกของเสียง → **Effect → Fading → Fade In**
> 2. เลือกช่วงท้าย 2–3 วินาที → **Effect → Fading → Fade Out**
> 3. ถ้าต้องการโค้งแบบอื่น ใช้ **Adjustable Fade** (เลือก Fade Up/Down, Mid-fade Adjust และ Handy Presets) หรือ **Studio Fade Out** สำหรับจบเพลงแบบมืออาชีพ

<p align="center"><img src="images/w2_fades.png" alt="ภาพที่ 2.23 ไฟล์ที่ทำ Fade In (ช่วง 1–4 วินาที) และ Fade Out (ช่วง 8–11 วินาที)" width="760"></p>

<p align="center"><b>ภาพที่ 2.23 ไฟล์ที่ทำ Fade In (ช่วง 1–4 วินาที) และ Fade Out (ช่วง 8–11 วินาที)</b></p>

<p align="center"><img src="images/fx_adjfade.png" alt="ภาพที่ 2.24 Adjustable Fade" width="568"></p>

<p align="center"><b>ภาพที่ 2.24 Adjustable Fade</b></p>

### 2.9 ใช้ AI อย่างปลอดภัยและถูกจริยธรรม

- ใช้ AI อธิบายค่าและช่วยร่าง checklist ได้ แต่ **ค่าที่ใช้จริงต้องมาจากการฟังและการวัดของเรา**
- เสียงพูดที่ระบุตัวบุคคลได้เป็นข้อมูลส่วนบุคคลตาม พ.ร.บ.คุ้มครองข้อมูลส่วนบุคคล พ.ศ. 2562 — ห้ามอัปโหลดเสียงผู้อื่นเข้าเครื่องมือ AI หรือ ASR บนคลาวด์โดยไม่ได้รับความยินยอม
- บันทึกการใช้ AI ใน AI Log ทุกครั้ง

**ตัวอย่าง prompt**

```text
ฉันใช้ Audacity 3.7 ทำเสียงพอดแคสต์ เสียงพูดมีช่วงตะโกนและช่วงพูดเบา
ช่วยอธิบาย Threshold, Ratio, Attack, Release ของ Compressor แบบมือใหม่
แนะนำค่าเริ่มต้น 1 ชุด และบอกว่าฉันควรฟังสังเกตอะไร
ถ้าตั้งแรงเกินไปจะได้ยินอาการแบบไหน
```

### 2.10 สรุป

การทำความสะอาดเสียงพูดเริ่มจากวินิจฉัยปัญหา แล้วแก้ตามลำดับ: High-Pass ตัดเสียงต่ำ → Notch 50 Hz ตัดฮัม → Noise Reduction (เก็บ Profile ก่อนเสมอ) → EQ → Compressor คุมความต่างดัง-เบา → Normalize / Loudness ปรับระดับสุดท้าย → Fade เข้า-ออก ทุกขั้นต้อง Preview ฟัง Residue หรือ A/B และจดค่า สัปดาห์หน้าเราจะใช้เสียงที่สะอาดแล้วนี้สร้างเอฟเฟกต์และส่งออกผลงาน

## แบบฝึกปฏิบัติสัปดาห์ที่ 2 (Practice Labs)

เก็บไฟล์ในโฟลเดอร์ `รหัสนักศึกษา/week02/` ส่งภายในคาบ (ถ้ามีไมโครโฟน ให้ทำ Lab 2.2–2.3 กับเสียงของตนเองอีกรอบเป็นงานเสริม)

### Lab 2.1 วินิจฉัยเสียง (20 นาที)

> **ขั้นตอน**
>
> 1. เปิด `voice_noisy.wav` ฟังทั้งไฟล์ (ลดเสียงก่อน)
> 2. ระบุช่วงเวลาของปัญหาทั้ง 4 แบบ (ดูภาพที่ 2.1) กรอกตาราง
> 3. เลือกช่วงที่มีแต่เสียงรบกวน → Plot Spectrum → จดความถี่ของยอดแหลม 2 ยอด จับภาพ `L21_noise_spectrum.png`

| ปัญหา | ช่วงเวลา (วินาที) | หลักฐาน (สิ่งที่เห็น/ได้ยิน) |
| --- | --- | --- |
| เสียงรบกวนช่วงเงียบ |  |  |
| พูดดังเกิน |  |  |
| พูดเบาเกิน |  |  |
| ยอดฮัมในสเปกตรัม (Hz) |  |  |

### Lab 2.2 ทำความสะอาดเสียง (40 นาที)

> **ขั้นตอน**
>
> 1. Edit → Duplicate เก็บแทร็กต้นฉบับไว้ แล้ว Mute แทร็กต้นฉบับ
> 2. High-Pass Filter 80 Hz, 12 dB
> 3. Notch Filter 50 Hz (Q = 10) และ 150 Hz ถ้าจำเป็น
> 4. Noise Reduction: Get Noise Profile จากช่วงเงียบ → เลือกทั้งไฟล์ → ทดลอง 3 ค่า (6, 12, 20 dB) ฟัง Residue ทุกค่า แล้วเลือกค่าที่ดีที่สุด
> 5. จับภาพรูปคลื่นก่อน-หลัง `L22_compare.png` และ Export `L22_clean.wav`

| Noise reduction (dB) | สิ่งที่ได้ยินใน Residue | เสียงพูดหลังลด (ชัด / มีเสียงหุ่นยนต์ / ใต้น้ำ) | เลือก? |
| --- | --- | --- | --- |
| 6 |  |  |  |
| 12 |  |  |  |
| 20 |  |  |  |

### Lab 2.3 คุมความดังและทำ Fade (35 นาที)

> **ขั้นตอน**
>
> 1. ใช้ไฟล์จาก Lab 2.2 → **Compressor**: Threshold −25 dB, Ratio 4, Attack 10 ms, Release 150 ms, Make-up 6 dB → ปรับจนช่วงพูดเบาได้ยินชัด
> 2. **Limiter**: Make-up target −1 dB
> 3. **Loudness Normalization**: perceived loudness = **−16 LUFS** (มาตรฐานพอดแคสต์)
> 4. Fade In 0.5 วินาทีแรก และ Fade Out 1 วินาทีสุดท้าย
> 5. เปิด View → Show Clipping in Waveform ตรวจว่าไม่มีเส้นแดง จับภาพ `L23_final.png` และ Export `L23_final.wav`

| ขั้น | ค่าที่ใช้จริง | ผลที่ได้ยิน |
| --- | --- | --- |
| Compressor |  |  |
| Limiter |  |  |
| Loudness Normalization |  |  |
| Fade In / Out |  |  |

### สิ่งที่ต้องส่ง (Deliverables)

- `L21_noise_spectrum.png` + ตาราง Lab 2.1
- `L22_compare.png`, `L22_clean.wav` + ตาราง Lab 2.2
- `L23_final.png`, `L23_final.wav` + ตาราง Lab 2.3
- AI Log (ถ้าใช้) และใบยินยอม (ถ้าใช้เสียงผู้อื่น)

### เกณฑ์การให้คะแนน (10 คะแนน)

| เกณฑ์ | รายละเอียด | คะแนน |
| --- | --- | --- |
| วินิจฉัยปัญหา | ระบุ 4 ปัญหาพร้อมช่วงเวลาและหลักฐานถูกต้อง (Lab 2.1) | 2 |
| ลดเสียงรบกวน | ใช้ Profile ถูกช่วง ทดลอง 3 ค่า เลือกค่าด้วยเหตุผล ไม่มีอาการ artifacts ชัดเจน (Lab 2.2) | 3 |
| คุมความดัง | ช่วงเบา-ดังใกล้กัน ไม่มี clipping ตั้ง −16 LUFS ถูกต้อง (Lab 2.3) | 3 |
| Fade และไฟล์ส่ง | Fade เป็นธรรมชาติ ตั้งชื่อไฟล์ครบ | 1 |
| AI Log / จริยธรรม | บันทึกตามจริง เคารพความเป็นส่วนตัวของเจ้าของเสียง | 1 |
| **รวม** |  | **10** |

## แบบทดสอบท้ายบทที่ 2

**1. ขั้นแรกของการใช้ Noise Reduction คืออะไร**

- ก. เลือกทั้งไฟล์แล้วกด OK ทันที
- ข. เลือกช่วงที่มีแต่เสียงรบกวนแล้วกด Get Noise Profile
- ค. ตั้ง Noise reduction เป็น 48 dB
- ง. ใช้ Compressor ก่อน

**2. ในหน้าต่าง Noise Reduction ตัวเลือก Residue ใช้ทำอะไร**

- ก. ฟังเฉพาะเสียงที่ถูกลบออก เพื่อตรวจว่าลบเสียงพูดไปหรือไม่
- ข. เพิ่มเสียงรบกวน
- ค. บันทึกไฟล์อัตโนมัติ
- ง. ปิดหน้าต่าง

**3. เสียงฮัมจากระบบไฟฟ้าในประเทศไทยมักอยู่ที่ความถี่ใด**

- ก. 60 Hz เท่านั้น
- ข. 1 kHz
- ค. 50 Hz และฮาร์มอนิก เช่น 150 Hz
- ง. 15 kHz

**4. ข้อใดเป็นอาการของการลดเสียงรบกวนมากเกินไป**

- ก. เสียงดังขึ้นทุกช่วง
- ข. เสียงพูดเหมือนอยู่ใต้น้ำหรือมีเสียงวิ้ง ๆ แบบหุ่นยนต์
- ค. ไฟล์ยาวขึ้น
- ง. เสียงกลายเป็นสเตอริโอ

**5. 0 dBFS หมายถึงอะไร**

- ก. ความเงียบสนิท
- ข. ความดังเฉลี่ยของพอดแคสต์
- ค. ระดับเสียงรบกวน
- ง. ระดับสูงสุดที่ระบบดิจิทัลเก็บได้

**6. Normalize ต่างจาก Loudness Normalization อย่างไร**

- ก. เหมือนกันทุกประการ
- ข. Normalize ใช้ลดเสียงรบกวน
- ค. Normalize ปรับตามยอดสูงสุด ส่วน Loudness ปรับตามความดังที่หูรับรู้ (LUFS)
- ง. Loudness ใช้ตัดเสียงทุ้ม

**7. ใน Compressor ถ้า Ratio = 4 และเสียงดังเกิน Threshold 8 dB เสียงที่ออกมาจะเกิน Threshold ประมาณเท่าใด (ก่อน Make-up)**

- ก. 2 dB
- ข. 4 dB
- ค. 8 dB
- ง. 32 dB

**8. Make-up gain ใน Compressor มีไว้เพื่ออะไร**

- ก. ลดเสียงรบกวน
- ข. เปลี่ยนความเร็ว
- ค. ยกความดังทั้งไฟล์ชดเชยหลังการบีบอัด
- ง. ตัดเสียงแหลม

**9. เป้าหมายความดังที่อุตสาหกรรมพอดแคสต์ส่วนใหญ่ใช้คือเท่าใด**

- ก. −16 LUFS
- ข. 0 LUFS
- ค. −40 LUFS
- ง. +6 LUFS

**10. ข้อใดคือลำดับการทำความสะอาดเสียงพูดที่เหมาะสมที่สุด**

- ก. Compressor → Noise Reduction → High-Pass → Fade
- ข. Loudness → Fade → Noise Reduction
- ค. Fade → Compressor → High-Pass
- ง. High-Pass → Noise Reduction → Compressor → Loudness → Fade

## เอกสารอ้างอิง

- Audacity Team. (n.d.). *Audacity 3.7 reference manual*. https://manual.audacityteam.org/
- European Broadcasting Union. (n.d.). *EBU R 128: Loudness normalisation and permitted maximum level of audio signals*. https://tech.ebu.ch/publications/r128
- Apple Inc. (n.d.). *Apple Podcasts: Audio requirements*. https://podcasters.apple.com/
- Izhaki, R. (2017). *Mixing audio: Concepts, practices, and tools* (3rd ed.). Routledge.
- พระราชบัญญัติคุ้มครองข้อมูลส่วนบุคคล พ.ศ. 2562. (2562). *ราชกิจจานุเบกษา*.
- ภาพหน้าจอทั้งหมดจับจาก Audacity 3.7.3 โดยผู้จัดทำ · ไฟล์เสียงฝึกสังเคราะห์ด้วย eSpeak NG และ Python เพื่อการสอน

---

<sub>EQ & Effects in Audacity · สัปดาห์ที่ 2 · คณะเทคโนโลยีสารสนเทศ มหาวิทยาลัยราชภัฏร้อยเอ็ด</sub>
