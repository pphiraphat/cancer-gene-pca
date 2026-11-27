# Cancer Type Classification from Gene Expression with PCA

การจำแนกชนิดมะเร็งจากข้อมูลการแสดงออกของยีน (RNA-Seq) ด้วย Logistic Regression และ Random Forest พร้อมเปรียบเทียบผลก่อนและหลังลดมิติด้วย Principal Component Analysis (PCA)

> Final assignment — Mathematics for Data Science (01236252), ภาคเรียนที่ 1 ปีการศึกษา 2569
> คณะวิศวกรรมศาสตร์ สถาบันเทคโนโลยีพระจอมเกล้าเจ้าคุณทหารลาดกระบัง

## สรุปผล

ใช้ระดับการแสดงออกของยีน 20,531 ยีน จากชิ้นเนื้อเนื้องอก 801 ตัวอย่าง ทำนายมะเร็ง 5 ชนิด ได้แก่ BRCA (เต้านม), KIRC (ไต), LUAD (ปอด), PRAD (ต่อมลูกหมาก) และ COAD (ลำไส้ใหญ่)

| แบบจำลอง | การตั้งค่า | จำนวนมิติ | CV F1 (5-fold) | Test F1 | เวลาฝึก (วินาที) |
|---|---|---:|---:|---:|---:|
| Logistic Regression | ไม่ลดมิติ | 20,254 | 0.999 ± 0.003 | 0.995 | 0.272 |
| Logistic Regression | PCA 90% variance | 310 | 0.999 ± 0.003 | **1.000** | 0.016 |
| Logistic Regression | PCA k = 10 | 10 | 0.995 ± 0.006 | 0.995 | 0.008 |
| Random Forest | ไม่ลดมิติ | 20,254 | 0.997 ± 0.003 | 0.995 | 0.637 |
| Random Forest | PCA 90% variance | 310 | 0.973 ± 0.014 | 0.940 | 0.459 |
| Random Forest | PCA k = 10 | 10 | 0.980 ± 0.011 | 0.969 | 0.408 |

ชุดทดสอบมี 161 ตัวอย่าง (stratified 80/20) ค่า F1 ทั้งหมดเป็น macro average

- **PCA ลดมิติได้ 65 เท่า** (20,254 → 310 components) โดยยังเก็บความแปรปรวนได้ 90%
- **PCA ช่วย Logistic Regression** ทำนายชุดทดสอบถูกทั้งหมดและฝึกเร็วขึ้นราว 17 เท่า
- **PCA ทำให้ Random Forest แย่ลง** เพราะต้นไม้แบ่งข้อมูลทีละแกน แต่หลัง PCA แต่ละแกนเป็นผลรวมของยีนนับหมื่นตัว
- **คู่ที่แยกยากที่สุดคือ LUAD กับ BRCA** ข้อผิดพลาดส่วนใหญ่คือมะเร็งปอดที่ถูกทายเป็นมะเร็งเต้านม

![Workflow](figures/fig00_workflow.png)

## ชุดข้อมูล

[Gene Expression Cancer RNA-Seq](https://archive.ics.uci.edu/dataset/401/gene+expression+cancer+rna+seq) จาก UCI Machine Learning Repository (ข้อมูลต้นทางจากโครงการ TCGA Pan-Cancer) ขนาดประมาณ 70 MB

ชุดข้อมูลไม่ได้อยู่ใน repository นี้ notebook จะดาวน์โหลดและแตกไฟล์ลงโฟลเดอร์ `data/` ให้อัตโนมัติเมื่อรันครั้งแรก

## วิธีรัน

```bash
pip install -r requirements.txt
jupyter notebook cancer_gene_pca.ipynb
```

จากนั้นเลือก **Kernel → Restart & Run All** ใช้เวลารันทั้งไฟล์ประมาณ 3 นาที ผลลัพธ์ทำซ้ำได้เพราะกำหนด `random_state = 42`

ทดสอบกับ Python 3.14, scikit-learn 1.9, pandas 3.0, NumPy 2.4, Matplotlib 3.11 และ seaborn 0.13

## โครงสร้าง

```
cancer_gene_pca.ipynb   โค้ดทั้งหมด พร้อมคำอธิบายและผลลัพธ์ที่รันแล้ว
figures/                กราฟที่ส่งออกจาก notebook
requirements.txt        ไลบรารีที่ต้องใช้
data/                   (สร้างอัตโนมัติ ไม่อยู่ใน git)
```

ขั้นตอนใน notebook ตามกระบวนการ CRISP-DM: โหลดข้อมูล → EDA → เตรียมข้อมูล → สร้างแบบจำลอง → ประเมินผล → PCA → เปรียบเทียบก่อน/หลัง → สรุปผล

การตัดยีนคงที่ Standardization และ PCA อยู่ใน scikit-learn `Pipeline` จึงเรียนรู้จากชุดฝึกเท่านั้น ป้องกัน data leakage ทั้งตอน cross-validation และตอนวัดผลบนชุดทดสอบ

## อ้างอิง

- Fiorini, S. (2016). Gene expression cancer RNA-Seq [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5R88H
- The Cancer Genome Atlas Research Network et al. (2013). The Cancer Genome Atlas Pan-Cancer analysis project. *Nature Genetics, 45*(10), 1113–1120. https://doi.org/10.1038/ng.2764
- Jolliffe, I. T., & Cadima, J. (2016). Principal component analysis: A review and recent developments. *Phil. Trans. R. Soc. A, 374*(2065), 20150202. https://doi.org/10.1098/rsta.2015.0202
- Breiman, L. (2001). Random forests. *Machine Learning, 45*(1), 5–32. https://doi.org/10.1023/A:1010933404324
