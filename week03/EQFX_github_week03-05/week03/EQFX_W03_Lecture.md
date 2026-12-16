# สัปดาห์ที่ 3: เอฟเฟกต์สร้างสรรค์ Realtime Effects และการส่งออก

*Delay, Reverb, Pitch, Modulation, Realtime Effects and Export*

**เอกสารประกอบการสอนแบบภาพบรรยาย — ชุดปฏิบัติการ EQ และ Effect ใน Audacity สำหรับผู้เริ่มต้น**

- ชุดการเรียนรู้ 3 สัปดาห์ · สัปดาห์ละ 3 ชั่วโมง · ไม่ต้องมีพื้นฐานมาก่อน
- อาจารย์ ดร.เขมวิทย์ จิตตะยโศธร
- สาขาวิชาวิทยาการมัลติมีเดียปัญญาประดิษฐ์ คณะเทคโนโลยีสารสนเทศ มหาวิทยาลัยราชภัฏร้อยเอ็ด

---

## แผนบริหารการสอนประจำสัปดาห์ที่ 3

| รายการ | รายละเอียด |
| --- | --- |
| ชุดการเรียนรู้ | EQ และ Effect ใน Audacity สำหรับผู้เริ่มต้น (3 สัปดาห์) |
| หัวข้อสัปดาห์นี้ | Echo/Delay/Reverb · Pitch และ Tempo · Distortion และ Modulation · Realtime Effects · Export · Mini-project |
| เวลาเรียน | 3 ชั่วโมง (180 นาที) แบบ Workshop |
| พื้นฐานที่ใช้ | สัปดาห์ที่ 1 (EQ) และสัปดาห์ที่ 2 (Noise Reduction, Compressor, Loudness, Fade) |
| ไฟล์ฝึก | `voice_clean.wav` · `music_loop.wav` · ไฟล์ `L23_final.wav` จากสัปดาห์ที่ 2 · เสียงของนักศึกษาเอง |

### ผลลัพธ์การเรียนรู้ (ระดับ Bloom)

| LO | เมื่อจบสัปดาห์ นักศึกษาสามารถ… | ระดับ |
| --- | --- | --- |
| LO1 | บอกหน้าที่ของ Echo, Delay, Reverb, Change Pitch/Tempo/Speed, Distortion, Phaser, Tremolo, Wahwah ได้ | จำ |
| LO2 | อธิบายความต่างระหว่างเอฟเฟกต์แบบเขียนทับ (destructive) กับ Realtime Effects ได้ | เข้าใจ |
| LO3 | ใช้เอฟเฟกต์ตามสูตรที่กำหนดเพื่อสร้างเสียงสไตล์ต่าง ๆ ได้ | ประยุกต์ |
| LO4 | วิเคราะห์ว่าพารามิเตอร์ใด (เช่น Room size, Decay, Semitones) ทำให้เสียงเปลี่ยนไปอย่างไร | วิเคราะห์ |
| LO5 | เลือกรูปแบบไฟล์ส่งออกให้เหมาะกับปลายทาง และประเมินผลงานเพื่อนตามเกณฑ์ได้ | ประเมิน |
| LO6 | สร้างเสียงเปิดตัว (intro) 20–30 วินาทีที่รวม EQ, การทำความสะอาด และเอฟเฟกต์สร้างสรรค์ได้ | สร้างสรรค์ |

### ลำดับกิจกรรม (180 นาที)

| นาทีที่ | กิจกรรม | หัวข้อ |
| --- | --- | --- |
| 0–10 | เช็กความพร้อม 5 ข้อ เปิดไฟล์จากสัปดาห์ที่แล้ว | — |
| 10–40 | สาธิต: Delay & Reverb · Pitch & Tempo · Distortion & Modulation | 3.2–3.4 |
| 40–80 | **Lab 3.1** Effect Playground — สูตรเสียง 6 สูตร | ใบงานท้ายบท |
| 80–90 | พัก |  |
| 90–110 | สาธิต: Realtime Effects · Export · ขั้นตอนทำ Mini-project | 3.5–3.7 |
| 110–125 | **Lab 3.2** สร้าง Realtime Effect Chain | ใบงานท้ายบท |
| 125–170 | **Lab 3.3** Mini-project เสียงเปิดตัว “คลังเสียงอีสานดิจิทัล” | ใบงานท้ายบท |
| 170–180 | Gallery ฟังผลงาน โหวต ส่งงาน แบบทดสอบท้ายบท | แบบทดสอบ |

## เช็กความพร้อมก่อนเรียน (5 ข้อ)

**1. เสียงที่ได้ยินในถ้ำหรือโบสถ์ใหญ่ ๆ ที่ค้างอยู่หลังพูดเรียกว่าอะไร**

- ก. เสียงซ่า
- ข. เสียงก้อง (Reverb)
- ค. เสียงฮัม
- ง. เสียงแตก

**2. เสียงตะโกนในหุบเขาแล้วได้ยิน “ซ้ำกลับมา” หลายครั้งเรียกว่าอะไร**

- ก. Compressor
- ข. Normalize
- ค. High-Pass
- ง. Echo

**3. ถ้าเปิดคลิปด้วยความเร็ว 2 เท่า เสียงพูดมักเปลี่ยนอย่างไร**

- ก. ช้าลงและทุ้มลง
- ข. เท่าเดิม
- ค. เร็วขึ้นและแหลมขึ้น
- ง. เงียบหายไป

**4. สัปดาห์ที่แล้ว เป้าหมายความดังของพอดแคสต์คือเท่าใด**

- ก. −16 LUFS
- ข. 0 dBFS
- ค. −60 LUFS
- ง. +10 LUFS

**5. ไฟล์ใดเหมาะเป็นไฟล์ต้นฉบับสำหรับนำไปตัดต่อต่อ**

- ก. MP3 คุณภาพต่ำ
- ข. ไฟล์ภาพ PNG
- ค. WAV
- ง. ไฟล์ข้อความ TXT

## บทที่ 3 เอฟเฟกต์สร้างสรรค์ Realtime Effects และการส่งออก

### 3.1 จาก “ซ่อมเสียง” สู่ “สร้างเสียง”

สองสัปดาห์แรกเราใช้เครื่องมือเพื่อ **แก้ปัญหา** สัปดาห์นี้เราใช้เอฟเฟกต์เพื่อ **เล่าเรื่อง** — ทำให้เสียงพูดเหมือนอยู่ในถ้ำ ทำเสียงตัวละครเกมให้เป็นสัตว์ประหลาด หรือทำเสียงวิทยุสื่อสาร เป้าหมายปลายสัปดาห์คือเสียงเปิดตัว (intro) ของ “คลังเสียงอีสานดิจิทัล” ความยาว 20–30 วินาที

| หมวดในเมนู Effect | เอฟเฟกต์ | เปลี่ยนอะไรของเสียง |
| --- | --- | --- |
| Delay and Reverb | Delay, Echo, Reverb | พื้นที่และเวลา |
| Pitch and Tempo | Change Pitch, Change Tempo, Change Speed and Pitch | ระดับเสียงและความเร็ว |
| Distortion and Modulation | Distortion, Phaser, Tremolo, Wahwah | สีสันและการเคลื่อนไหว |
| Special | Reverse (เล่นกลับหลัง), Repeat | ลูกเล่นพิเศษ |

### 3.2 Delay and Reverb — เพิ่มพื้นที่ให้เสียง

<p align="center"><img src="images/sub_delay.png" alt="ภาพที่ 3.1 เมนู Effect → Delay and Reverb" width="560"></p>

<p align="center"><b>ภาพที่ 3.1 เมนู Effect → Delay and Reverb</b></p>

#### 3.2.1 Echo — เสียงสะท้อนซ้ำเป็นจังหวะ

<p align="center"><img src="images/d3_echo.png" alt="ภาพที่ 3.2 Echo: เสียงซ้ำทุก Delay time และเบาลงตาม Decay factor" width="760"></p>

<p align="center"><b>ภาพที่ 3.2 Echo: เสียงซ้ำทุก Delay time และเบาลงตาม Decay factor</b></p>

<p align="center"><img src="images/fx_echo.png" alt="ภาพที่ 3.3 หน้าต่าง Echo มี 2 ค่า: Delay time (วินาที) และ Decay factor" width="310"></p>

<p align="center"><b>ภาพที่ 3.3 หน้าต่าง Echo มี 2 ค่า: Delay time (วินาที) และ Decay factor</b></p>

**Delay time** = ระยะห่างระหว่างเสียงซ้ำ · **Decay factor** = แต่ละครั้งเหลือกี่เท่าของครั้งก่อน (0.5 = ครึ่งหนึ่ง) ค่า Decay ใกล้ 1 จะซ้ำนานมากและอาจดังจนแตก

<p align="center"><img src="images/w3_echo_compare.png" alt="ภาพที่ 3.4 เสียงพูดก่อน (บน) และหลังใส่ Echo 0.35 วินาที Decay 0.5 (ล่าง) — หางเสียงยืดออก" width="760"></p>

<p align="center"><b>ภาพที่ 3.4 เสียงพูดก่อน (บน) และหลังใส่ Echo 0.35 วินาที Decay 0.5 (ล่าง) — หางเสียงยืดออก</b></p>

> [!TIP]
> **💡 Echo ไม่ยืดความยาวไฟล์**
>
> Echo ทำงานเฉพาะในช่วงที่เลือก ถ้าต้องการให้หางเสียงต่อหลังคำสุดท้าย ให้เลือกเผื่อช่วงเงียบหลังเสียงไว้ด้วย หรือเพิ่มความเงียบด้วย **Generate → Silence…** ก่อน
>
> ถ้าต้องการควบคุมละเอียดกว่า (จำนวนครั้ง เปลี่ยน pitch ทุกครั้งที่ซ้ำ ยืดความยาวไฟล์) ใช้ **Delay** (ภาพที่ 3.5)

<p align="center"><img src="images/fx_delay.png" alt="ภาพที่ 3.5 หน้าต่าง Delay — Delay type, Delay level per echo, Delay time, Pitch change, Number of echoes, Allow duration to change" width="560"></p>

<p align="center"><b>ภาพที่ 3.5 หน้าต่าง Delay — Delay type, Delay level per echo, Delay time, Pitch change, Number of echoes, Allow duration to change</b></p>

#### 3.2.2 Reverb — จำลองห้อง

ในห้องจริง เสียงเดินทางถึงหูเราทั้งทางตรงและสะท้อนผนังนับพันครั้ง Reverb จำลองสิ่งนี้ (ภาพที่ 3.6) ห้องใหญ่และผนังแข็ง = หางเสียงยาว ห้องเล็กมีผ้าม่าน = หางสั้น

<p align="center"><img src="images/d3_reverb.png" alt="ภาพที่ 3.6 ส่วนประกอบของเสียงก้อง: เสียงตรง สะท้อนช่วงแรก และหางเสียง" width="760"></p>

<p align="center"><b>ภาพที่ 3.6 ส่วนประกอบของเสียงก้อง: เสียงตรง สะท้อนช่วงแรก และหางเสียง</b></p>

<p align="center"><img src="images/fx_reverb.png" alt="ภาพที่ 3.7 หน้าต่าง Reverb ของ Audacity 3.7" width="366"></p>

<p align="center"><b>ภาพที่ 3.7 หน้าต่าง Reverb ของ Audacity 3.7</b></p>

| ค่า | ความหมาย (เปรียบเทียบ) |
| --- | --- |
| Room Size (%) | ขนาดห้อง — มาก = ห้องโถง/โบสถ์ |
| Pre-delay (ms) | เวลาก่อนเสียงก้องเริ่ม — มากขึ้น = รู้สึกว่าห้องใหญ่และเสียงพูดยังชัด |
| Reverberance (%) | ความยาวของหางเสียง |
| Damping (%) | ความ “ทึบ” ของผนัง — มาก = เสียงแหลมในหางเสียงหายเร็ว เหมือนห้องมีผ้าม่าน |
| Tone Low / Tone High (%) | EQ ของเสียงก้อง (ตัดทุ้มหรือแหลมของหางเสียง) |
| Wet Gain / Dry Gain (dB) | ความดังของเสียงก้อง (wet) และเสียงต้นฉบับ (dry) |
| Stereo Width (%) | ความกว้างซ้าย–ขวาของเสียงก้อง |
| Wet Only | ฟังเฉพาะเสียงก้อง ไม่มีเสียงต้นฉบับ |

| บรรยากาศ | Room Size | Pre-delay | Reverberance | Damping | Wet Gain |
| --- | --- | --- | --- | --- | --- |
| ห้องน้ำเล็ก | 20 | 5 | 40 | 10 | −3 |
| ห้องเรียน | 50 | 10 | 45 | 50 | −6 |
| โบสถ์/ห้องโถง | 100 | 40 | 90 | 30 | −2 |
| ถ้ำ (ใช้คู่ Echo เบา ๆ) | 90 | 60 | 100 | 20 | 0 |

### 3.3 Pitch and Tempo — สูงต่ำและเร็วช้า

<p align="center"><img src="images/sub_pitch.png" alt="ภาพที่ 3.8 เมนู Effect → Pitch and Tempo" width="560"></p>

<p align="center"><b>ภาพที่ 3.8 เมนู Effect → Pitch and Tempo</b></p>

<p align="center"><img src="images/d3_pitch_tempo.png" alt="ภาพที่ 3.9 ความต่างของ Change Pitch, Change Tempo และ Change Speed and Pitch" width="760"></p>

<p align="center"><b>ภาพที่ 3.9 ความต่างของ Change Pitch, Change Tempo และ Change Speed and Pitch</b></p>

| เครื่องมือ | ระดับเสียง | ความยาว | ใช้เมื่อ |
| --- | --- | --- | --- |
| Change Pitch | เปลี่ยน | เท่าเดิม | ทำเสียงตัวละคร ปรับคีย์เพลง |
| Change Tempo | เท่าเดิม | เปลี่ยน | ย่อ/ยืดเสียงพูดให้พอดีเวลาคลิป |
| Change Speed and Pitch | เปลี่ยน | เปลี่ยน | เสียงเร่งเทป/สโลว์โมชัน |
| Paulstretch | เท่าเดิม | ยืดมาก ๆ | สร้างเสียงบรรยากาศลอย ๆ จากเสียงสั้น |

<p align="center"><img src="images/fx_changepitch_set.png" alt="ภาพที่ 3.10 Change Pitch ตั้ง Semitones = +4 โปรแกรมคำนวณ Percent Change = 25.992% ให้อัตโนมัติ" width="376"></p>

<p align="center"><b>ภาพที่ 3.10 Change Pitch ตั้ง Semitones = +4 โปรแกรมคำนวณ Percent Change = 25.992% ให้อัตโนมัติ</b></p>

ช่อง **Semitones (half-steps)** ใช้ง่ายที่สุด: +12 = สูงขึ้น 1 อ็อกเทฟ (เสียงชิปมังก์) −12 = ต่ำลง 1 อ็อกเทฟ (เสียงยักษ์) ช่อง Estimated Start Pitch เป็นเพียงการเดาของโปรแกรม เสียงพูดอาจเดาไม่แม่นก็ไม่เป็นไร

<p align="center"><img src="images/fx_changetempo.png" alt="ภาพที่ 3.11 Change Tempo — ใส่ Percent Change หรือความยาวใหม่ (Length) ได้โดยตรง" width="304"></p>

<p align="center"><b>ภาพที่ 3.11 Change Tempo — ใส่ Percent Change หรือความยาวใหม่ (Length) ได้โดยตรง</b></p>

<p align="center"><img src="images/fx_changespeed.png" alt="ภาพที่ 3.12 Change Speed and Pitch — Speed Multiplier 2.000 = เร็ว 2 เท่า" width="446"></p>

<p align="center"><b>ภาพที่ 3.12 Change Speed and Pitch — Speed Multiplier 2.000 = เร็ว 2 เท่า</b></p>

### 3.4 Distortion and Modulation — สีสันและการเคลื่อนไหว

<p align="center"><img src="images/sub_dist.png" alt="ภาพที่ 3.13 เมนู Effect → Distortion and Modulation" width="560"></p>

<p align="center"><b>ภาพที่ 3.13 เมนู Effect → Distortion and Modulation</b></p>

#### 3.4.1 Distortion — ทำให้เสียงแตกอย่างตั้งใจ

<p align="center"><img src="images/d3_distortion.png" alt="ภาพที่ 3.14 Distortion บิดรูปคลื่น (ซ้าย) ทำให้ยอดคลื่นเหลี่ยมและมีเสียงแหลมเพิ่ม (ขวา)" width="760"></p>

<p align="center"><b>ภาพที่ 3.14 Distortion บิดรูปคลื่น (ซ้าย) ทำให้ยอดคลื่นเหลี่ยมและมีเสียงแหลมเพิ่ม (ขวา)</b></p>

<p align="center"><img src="images/fx_distortion.png" alt="ภาพที่ 3.15 หน้าต่าง Distortion — Distortion type, Clipping level, Drive, Make-up Gain" width="522"></p>

<p align="center"><b>ภาพที่ 3.15 หน้าต่าง Distortion — Distortion type, Clipping level, Drive, Make-up Gain</b></p>

ต่างจาก clipping ในสัปดาห์ที่ 2 ที่เป็น “ความผิดพลาด” Distortion คือการบิดเสียงอย่างควบคุมได้ เช่น เสียงวิทยุสื่อสาร เสียงกีตาร์ไฟฟ้า หรือเสียงหุ่นยนต์ เริ่มจาก Distortion type = Soft Clipping หรือ Hard Clipping และ Drive ไม่เกิน 50 ก่อน

#### 3.4.2 Phaser · Tremolo · Wahwah — เอฟเฟกต์ที่มี LFO

เอฟเฟกต์กลุ่มนี้มี **LFO (Low Frequency Oscillator)** คือคลื่นช้า ๆ ที่หูไม่ได้ยิน แต่ทำหน้าที่ “หมุนปุ่มให้อัตโนมัติ” เป็นจังหวะ (ภาพที่ 3.16)

<p align="center"><img src="images/d3_lfo.png" alt="ภาพที่ 3.16 LFO หมุนปุ่มความดังให้ขึ้นลง = Tremolo" width="760"></p>

<p align="center"><b>ภาพที่ 3.16 LFO หมุนปุ่มความดังให้ขึ้นลง = Tremolo</b></p>

| เอฟเฟกต์ | LFO ควบคุมอะไร | ได้ยินเป็น | ค่าที่ลองปรับก่อน |
| --- | --- | --- | --- |
| Tremolo | ความดัง | เสียงสั่นเป็นจังหวะ | Frequency, Wet level |
| Phaser | การหักล้างของเฟสในบางความถี่ | เสียงหมุนวนเหมือนเครื่องบินไอพ่น | LFO Frequency, Depth, Feedback |
| Wahwah | ตำแหน่งฟิลเตอร์แบบแคบ | เสียง “วา-วา” แบบกีตาร์ยุค 70 | LFO Frequency, Depth, Resonance |

<p align="center"><img src="images/fx_tremolo.png" alt="ภาพที่ 3.17 Tremolo — Waveform type, Starting phase, Wet level, Frequency" width="511"></p>

<p align="center"><b>ภาพที่ 3.17 Tremolo — Waveform type, Starting phase, Wet level, Frequency</b></p>

<p align="center"><img src="images/fx_phaser.png" alt="ภาพที่ 3.18 Phaser" width="399"></p>

<p align="center"><b>ภาพที่ 3.18 Phaser</b></p>

<p align="center"><img src="images/fx_wahwah.png" alt="ภาพที่ 3.19 Wahwah" width="397"></p>

<p align="center"><b>ภาพที่ 3.19 Wahwah</b></p>

| สูตร | ขั้นตอน (เรียงตามลำดับ) |
| --- | --- |
| 📻 วิทยุสื่อสาร | High-Pass 400 Hz (24 dB) → Low-Pass 3000 Hz (24 dB) → Distortion: Soft Clipping, Drive 40 → Normalize −1 dB |
| 🐿️ ชิปมังก์ | Change Pitch +7 ถึง +12 semitones |
| 👹 สัตว์ประหลาด | Change Pitch −6 ถึง −8 semitones → Reverb (Room Size 80, Reverberance 70) → Bass and Treble: Bass +4 |
| ⛰️ ถ้ำ | Echo (Delay 0.25 s, Decay 0.35) → Reverb ตามสูตรถ้ำในตารางที่ 3.3 |
| 🤖 หุ่นยนต์ | Tremolo (Frequency 30–40 Hz, Wet level 80) → Phaser (Feedback 60) |
| 👻 เสียงกระซิบผี | Duplicate แทร็ก → ที่แทร็กสำเนา: Effect → Special → Reverse → Reverb (Room Size 100, ติ๊ก Wet Only) → Reverse อีกครั้ง → เล่นคู่กับแทร็กเดิม (ได้เสียงก้องที่ “มาก่อน” คำพูด) |

### 3.5 Realtime Effects — เอฟเฟกต์ที่ไม่ทำลายไฟล์

เอฟเฟกต์ที่ใช้จากเมนู Effect มาจนถึงตอนนี้เป็นแบบ **เขียนทับ (destructive)** — เมื่อกด Apply คลื่นเสียงถูกเปลี่ยนจริง (ย้อนได้ด้วย Undo) แต่ Audacity 3.2 ขึ้นไปมี **Realtime Effects** ที่ทำงานบนแทร็กขณะเล่น ไม่เปลี่ยนคลื่นเสียงต้นฉบับ จึงปรับหรือลบได้ทุกเมื่อ (ภาพที่ 3.20) Realtime Effects ใช้กับ **ทั้งแทร็ก** เสมอ และจะถูกฝังลงในไฟล์เมื่อ Export

<p align="center"><img src="images/d3_rt_vs_destructive.png" alt="ภาพที่ 3.20 เอฟเฟกต์แบบเขียนทับ เทียบกับ Realtime Effects" width="760"></p>

<p align="center"><b>ภาพที่ 3.20 เอฟเฟกต์แบบเขียนทับ เทียบกับ Realtime Effects</b></p>

> **🖱️ ลองทำตาม**
>
> 1. คลิกปุ่ม **Effects** บนแผงควบคุมแทร็ก (หรือกด **E**) แผง Realtime Effects จะเปิดทางซ้าย
> 2. คลิก **Add effect** → **Audacity** → เลือกเอฟเฟกต์ (ภาพที่ 3.21)
> 3. หน้าต่างตั้งค่าจะเปิด ปรับค่าขณะกด Space เล่นเพลง — ได้ยินผลทันที แล้วปิดหน้าต่างได้เลย
> 4. เพิ่มเอฟเฟกต์ตัวที่สอง สาม ต่อกันเป็น **chain** — ลำดับบนลงล่างคือลำดับการประมวลผล ลากที่จุดจับด้านซ้ายเพื่อสลับลำดับ
> 5. กดปุ่มเปิด/ปิด (ไอคอน power) เพื่อเทียบเสียงมี/ไม่มีเอฟเฟกต์

<p align="center"><img src="images/w3_rt_menu.png" alt="ภาพที่ 3.21 เอฟเฟกต์ในตัวที่ใช้แบบ Realtime ได้: Bass and Treble, Compressor, Distortion, Limiter, Phaser, Reverb, Wahwah" width="560"></p>

<p align="center"><b>ภาพที่ 3.21 เอฟเฟกต์ในตัวที่ใช้แบบ Realtime ได้: Bass and Treble, Compressor, Distortion, Limiter, Phaser, Reverb, Wahwah</b></p>

<p align="center"><img src="images/ann_w3_rt_reverb.png" alt="ภาพที่ 3.22 แผง Realtime Effects ที่ใส่ Reverb และหน้าต่างตั้งค่าแบบ realtime" width="760"></p>

<p align="center"><b>ภาพที่ 3.22 แผง Realtime Effects ที่ใส่ Reverb และหน้าต่างตั้งค่าแบบ realtime</b></p>

| หมายเลข | ส่วนประกอบ | ใช้ทำอะไร |
| --- | --- | --- |
| 1 | หัวแผง Realtime Effects | บอกชื่อแทร็กที่กำลังแก้ ปุ่ม power ด้านซ้ายเปิด/ปิดเอฟเฟกต์ทั้งชุด |
| 2 | รายการเอฟเฟกต์ | ปุ่ม power = เปิด/ปิดตัวนี้ · คลิกชื่อ = เปิดหน้าต่างตั้งค่า · ▾ = เปลี่ยน/ลบเอฟเฟกต์ |
| 3 | Add effect | เพิ่มเอฟเฟกต์ต่อท้าย chain |
| 4 | Master Effects | เอฟเฟกต์ที่มีผลกับ **ทุกแทร็ก** รวมกัน (เช่น Limiter ตัวสุดท้าย) |
| 5 | หน้าต่างตั้งค่า | ปรับขณะเล่นเพลงได้ทันที |
| 6 | ปุ่ม power ในหน้าต่าง | เปิด/ปิดเพื่อเทียบ A/B |

<p align="center"><img src="images/w3_rt_chain.png" alt="ภาพที่ 3.23 Chain ของ Realtime Effects: Reverb ตามด้วย Bass and Treble" width="760"></p>

<p align="center"><b>ภาพที่ 3.23 Chain ของ Realtime Effects: Reverb ตามด้วย Bass and Treble</b></p>

> [!TIP]
> **💡 อยากได้เอฟเฟกต์ Realtime มากกว่านี้**
>
> ติดตั้งปลั๊กอินรูปแบบ VST3, VST, LV2 หรือ LADSPA (และ Audio Units บน macOS) ได้ฟรีจากเว็บ plugins.audacityteam.org แล้วรีสตาร์ต Audacity

### 3.6 ส่งออกผลงาน (Export)

เลือก **File → Export Audio…** (Ctrl+Shift+E) Audacity จะผสมทุกแทร็กที่ไม่ได้ Mute รวมถึง Realtime Effects แล้วเขียนเป็นไฟล์เดียว

<p align="center"><img src="images/ann_w3_export.png" alt="ภาพที่ 3.24 หน้าต่าง Export Audio" width="554"></p>

<p align="center"><b>ภาพที่ 3.24 หน้าต่าง Export Audio</b></p>

| หมายเลข | ช่อง | แนะนำ |
| --- | --- | --- |
| 1 | File Name | ตั้งชื่อสื่อความหมาย เช่น `intro_v1_รหัสนักศึกษา.wav` |
| 2 | Folder / Browse… | โฟลเดอร์ที่เก็บไฟล์ |
| 3 | Format | WAV = ต้นฉบับคุณภาพเต็ม · MP3 = ไฟล์เล็กสำหรับเผยแพร่ · FLAC = เล็กลงแต่ไม่สูญเสียคุณภาพ |
| 4 | Channels | Mono สำหรับเสียงพูดอย่างเดียว · Stereo เมื่อมีเพลงหรือเสียงซ้าย–ขวา |
| 5 | Sample Rate | 48000 Hz สำหรับงานวิดีโอ · 44100 Hz สำหรับเพลง |
| 6 | Encoding | Signed 16-bit PCM สำหรับส่งงานทั่วไป · 24-bit สำหรับเก็บต้นฉบับ |
| 7 | Export Range | Entire Project = ทั้งโปรเจกต์ · Current Selection = เฉพาะช่วงที่เลือก |
| 8 | Export | ส่งออก (ใส่ชื่อผลงาน/ผู้สร้างได้ที่ปุ่ม Edit Metadata… ก่อนกด Export) |

### 3.7 ขั้นตอนทำ Mini-project และการใช้ AI

<p align="center"><img src="images/d3_project.png" alt="ภาพที่ 3.25 ขั้นตอนทำเสียงเปิดตัว 20–30 วินาที" width="760"></p>

<p align="center"><b>ภาพที่ 3.25 ขั้นตอนทำเสียงเปิดตัว 20–30 วินาที</b></p>

1. **Brief:** เขียน 2–3 บรรทัดว่าเสียงเปิดตัวนี้ใช้ที่ไหน อารมณ์แบบไหน
2. **เตรียมไฟล์:** ใช้เสียงพูดที่ทำความสะอาดแล้วจากสัปดาห์ที่ 2 และ `music_loop.wav` (นำเข้าหลายไฟล์ด้วย File → Import → Audio…) ลากคลิปด้วยแถบด้านบนของคลิปเพื่อเลื่อนตำแหน่งเวลา
3. **EQ ทุกแทร็ก:** เพลงพื้นหลังลองกดย่าน 2–4 kHz เล็กน้อยเพื่อเว้นที่ให้เสียงพูด
4. **Effect สร้างบรรยากาศ:** อย่างน้อย 2 เอฟเฟกต์จากบทนี้ และอย่างน้อย 1 ตัวเป็น Realtime
5. **ผสม:** ปรับแถบ Gain บนแผงแทร็กให้เพลงเบากว่าเสียงพูดชัดเจน (ประมาณ 10–15 dB)
6. **Loudness:** Export ต้นฉบับ WAV แล้วเปิดกลับมา ทำ Loudness Normalization −16 LUFS และ Limiter −1 dB
7. **Export + AI Log:** ส่ง WAV และ MP3

**ตัวอย่าง prompt สำหรับคิด brief (ใช้ AI ช่วยคิด ไม่ใช่ทำแทน)**

```text
ช่วยเสนอแนวคิดเสียงเปิดตัว 25 วินาที สำหรับคลิปประชาสัมพันธ์
'คลังเสียงอีสานดิจิทัล' จังหวัดร้อยเอ็ด 3 แนว
แต่ละแนวบอกอารมณ์ ลำดับเหตุการณ์เสียง และเอฟเฟกต์ใน Audacity 3.7 ที่ควรใช้
(Echo, Reverb, Change Pitch, Phaser, Tremolo, Wahwah, Distortion)
```

> [!WARNING]
> **⚠️ ลิขสิทธิ์และเครดิต**
>
> ใช้เพลงและเสียงที่สร้างเอง ได้รับอนุญาต หรือมีสัญญาอนุญาตที่ให้ใช้ได้ (เช่น CC0 / CC BY) และใส่เครดิตตามเงื่อนไข
>
> ถ้าใช้ AI สร้างเสียงหรือเพลง ให้ระบุเครื่องมือในเครดิตและ AI Log และตรวจเงื่อนไขการใช้งานของเครื่องมือนั้น

### 3.8 สรุปทั้ง 3 สัปดาห์

| อยากทำอะไร | เมนู | สัปดาห์ |
| --- | --- | --- |
| ดูความถี่ | Analyze → Plot Spectrum / มุมมอง Spectrogram | 1 |
| ปรับโทนเสียง | Effect → EQ and Filters → Bass and Treble / Graphic EQ / Filter Curve EQ | 1 |
| ตัดเสียงต่ำ/สูง/ฮัม | Effect → EQ and Filters → High-Pass / Low-Pass / Notch | 1–2 |
| ลดเสียงซ่า | Effect → Noise Removal and Repair → Noise Reduction | 2 |
| คุมความดัง | Effect → Volume and Compression → Compressor / Limiter / Normalize / Loudness Normalization | 2 |
| เข้า-ออกนุ่มนวล | Effect → Fading | 2 |
| พื้นที่และเสียงก้อง | Effect → Delay and Reverb | 3 |
| สูงต่ำ เร็วช้า | Effect → Pitch and Tempo | 3 |
| สีสันและการเคลื่อนไหว | Effect → Distortion and Modulation | 3 |
| เอฟเฟกต์ที่แก้ได้ตลอด | ปุ่ม Effects บนแทร็ก / กด E | 3 |
| ส่งออก | File → Export Audio… (Ctrl+Shift+E) | 3 |

## แบบฝึกปฏิบัติสัปดาห์ที่ 3 (Practice Labs)

เก็บไฟล์ในโฟลเดอร์ `รหัสนักศึกษา/week03/` ส่งภายในคาบ

### Lab 3.1 Effect Playground (40 นาที)

> **ขั้นตอน**
>
> 1. เปิด `voice_clean.wav` หรือเสียงตนเอง เลือกประโยคสั้น ๆ 3–5 วินาที แล้ว Edit → Duplicate ไว้ 6 แทร็ก (Ctrl+D)
> 2. ทำสูตรในตารางที่ 3.6 แทร็กละ 1 สูตร (ฟัง Preview ทุกขั้น)
> 3. เปลี่ยนชื่อแทร็กให้ตรงสูตร (คลิกชื่อแทร็ก → Name…)
> 4. เลือกสูตรที่ชอบที่สุด 1 สูตร แล้วปรับค่าเองอย่างน้อย 2 ค่า จดผลที่เปลี่ยน
> 5. Export แต่ละแทร็ก (Solo ทีละแทร็ก แล้ว Export) ชื่อ `L31_สูตร.wav`

| สูตร | ค่าที่ใช้จริง | ได้ยินอะไร / ใช้ในงานแบบไหน |
| --- | --- | --- |
| วิทยุสื่อสาร |  |  |
| ชิปมังก์ |  |  |
| สัตว์ประหลาด |  |  |
| ถ้ำ |  |  |
| หุ่นยนต์ |  |  |
| กระซิบผี |  |  |
| สูตรที่ปรับเอง |  |  |

### Lab 3.2 Realtime Effect Chain (15 นาที)

> **ขั้นตอน**
>
> 1. เปิด `music_loop.wav` → กด E เปิดแผง Realtime Effects
> 2. ใส่ chain 3 ตัว: **Bass and Treble** (Bass +3) → **Phaser** → **Reverb** (Room Size 60)
> 3. สลับลำดับ Phaser กับ Reverb แล้วฟังว่าต่างกันอย่างไร
> 4. ปิด/เปิดทีละตัวด้วยปุ่ม power จับภาพแผง `L32_chain.png` และ Export `L32_music_fx.wav`

| ลำดับ | ได้ยินอย่างไร |
| --- | --- |
| Bass → Phaser → Reverb |  |
| Bass → Reverb → Phaser |  |

### Lab 3.3 Mini-project: เสียงเปิดตัว “คลังเสียงอีสานดิจิทัล” (45 นาที)

| ข้อกำหนด | รายละเอียด |
| --- | --- |
| ความยาว | 20–30 วินาที |
| องค์ประกอบ | เสียงพูด 1 ประโยคขึ้นไป (เสียงตนเองหรือเสียงที่ได้รับความยินยอม) + เพลง/เสียงพื้นหลัง |
| เทคนิคที่ต้องมี | EQ อย่างน้อย 1 · การทำความสะอาด/คุมความดังจากสัปดาห์ที่ 2 อย่างน้อย 1 · เอฟเฟกต์สร้างสรรค์อย่างน้อย 2 (Realtime อย่างน้อย 1) · Fade In/Out |
| ความดัง | −16 LUFS · ยอดไม่เกิน −1 dB · ไม่มี clipping |
| ไฟล์ส่ง | `L33_intro.wav` (48 kHz, 16-bit) + `L33_intro.mp3` + ไฟล์โปรเจกต์ `.aup3` + Brief + ตารางเอฟเฟกต์ที่ใช้ + AI Log + เครดิตเสียง |

| ลำดับ | แทร็ก | เอฟเฟกต์ (Destructive / Realtime) | ค่าที่ใช้ | เหตุผล |
| --- | --- | --- | --- | --- |
| 1 |  |  |  |  |
| 2 |  |  |  |  |
| 3 |  |  |  |  |
| 4 |  |  |  |  |
| 5 |  |  |  |  |

### เกณฑ์การให้คะแนน (10 คะแนน)

| เกณฑ์ | รายละเอียด | คะแนน |
| --- | --- | --- |
| Effect Playground | ทำครบ 6 สูตร ตั้งชื่อถูก จดค่าและผลที่ได้ยิน (Lab 3.1) | 2 |
| Realtime Chain | ใส่ chain ถูก อธิบายผลของลำดับได้ (Lab 3.2) | 1 |
| คุณภาพเสียง Mini-project | เสียงพูดชัด เพลงไม่กลบ ไม่มีเสียงรบกวนเด่น ไม่มี clipping −16 LUFS | 3 |
| ความคิดสร้างสรรค์ | เอฟเฟกต์ช่วยเล่าเรื่องและสอดคล้องกับ Brief | 2 |
| เอกสารประกอบ | Brief ตารางเอฟเฟกต์ ไฟล์ครบตามข้อกำหนด | 1 |
| จริยธรรม / AI Log / เครดิต | ใช้เสียงที่มีสิทธิ์ ใส่เครดิต บันทึก AI ตามจริง | 1 |
| **รวม** |  | **10** |

## แบบทดสอบท้ายบทที่ 3

**1. ใน Echo ถ้าตั้ง Decay factor = 0.5 เสียงซ้ำครั้งที่ 2 จะดังเท่าใดของต้นฉบับ**

- ก. 0.5 เท่า
- ข. 0.25 เท่า
- ค. 1 เท่า
- ง. 2 เท่า

**2. ค่า Room Size ใน Reverb ควบคุมอะไร**

- ก. ความเร็วของเสียง
- ข. ระดับเสียงสูงต่ำ
- ค. จำนวนแทร็ก
- ง. ขนาดของห้องที่จำลอง

**3. ต้องการทำเสียงพูดให้แหลมขึ้นแต่ความยาวเท่าเดิม ควรใช้เครื่องมือใด**

- ก. Change Tempo
- ข. Change Speed and Pitch
- ค. Change Pitch
- ง. Echo

**4. Change Pitch +12 semitones หมายถึงอะไร**

- ก. สูงขึ้น 1 อ็อกเทฟ
- ข. ต่ำลง 1 อ็อกเทฟ
- ค. เร็วขึ้น 12 เท่า
- ง. ดังขึ้น 12 dB

**5. เอฟเฟกต์ใดใช้ LFO หมุนความดังขึ้นลงเป็นจังหวะ**

- ก. Normalize
- ข. High-Pass Filter
- ค. Tremolo
- ง. Noise Reduction

**6. ข้อใดถูกต้องเกี่ยวกับ Realtime Effects ใน Audacity**

- ก. ไม่เปลี่ยนคลื่นเสียงต้นฉบับ ปรับหรือลบได้ทุกเมื่อ และใช้กับทั้งแทร็ก
- ข. เปลี่ยนคลื่นเสียงทันทีและแก้ไม่ได้
- ค. ใช้ได้เฉพาะช่วงที่เลือก
- ง. ไม่มีผลตอน Export

**7. ปุ่มลัดสำหรับเปิดแผง Realtime Effects คือข้อใด**

- ก. Ctrl+R
- ข. Space
- ค. Ctrl+Z
- ง. E

**8. สูตรเสียงวิทยุสื่อสารควรเริ่มด้วยอะไร**

- ก. Reverb ห้องใหญ่
- ข. High-Pass และ Low-Pass ให้เหลือย่านกลาง แล้วเพิ่ม Distortion
- ค. Change Pitch −12
- ง. Fade Out ทั้งไฟล์

**9. ไฟล์รูปแบบใดเหมาะกับการเก็บต้นฉบับคุณภาพเต็มเพื่อแก้ต่อ**

- ก. WAV
- ข. MP3 64 kbps
- ค. OGG คุณภาพต่ำสุด
- ง. ภาพหน้าจอ PNG

**10. ข้อใดเป็นการใช้เสียงในผลงานอย่างถูกจริยธรรม**

- ก. ดาวน์โหลดเพลงดังจากเว็บใดก็ได้
- ข. ใช้เสียงเพื่อนโดยไม่บอก
- ค. ใช้เสียงที่มีสิทธิ์ใช้และใส่เครดิตตามเงื่อนไข
- ง. ตัดเครดิตออกให้คลิปสวย

## เอกสารอ้างอิง

- Audacity Team. (n.d.). *Audacity 3.7 reference manual*. https://manual.audacityteam.org/
- Audacity Team. (n.d.). *Using master effects & realtime effects*. https://support.audacityteam.org/audio-editing/using-realtime-effects
- Audacity Team. (n.d.). *Audacity plugins*. https://plugins.audacityteam.org/
- Owsinski, B. (2017). *The mixing engineer's handbook* (4th ed.). Bobby Owsinski Media Group.
- ภาพหน้าจอทั้งหมดจับจาก Audacity 3.7.3 โดยผู้จัดทำ · ไฟล์เสียงฝึกสังเคราะห์เพื่อการสอน

---

<sub>EQ & Effects in Audacity · สัปดาห์ที่ 3 · คณะเทคโนโลยีสารสนเทศ มหาวิทยาลัยราชภัฏร้อยเอ็ด</sub>
