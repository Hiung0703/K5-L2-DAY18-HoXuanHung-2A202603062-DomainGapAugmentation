# Bao cao Day 18

Ma so: 2A202603062
Link fork GitHub: https://github.com/Hiung0703/K5-L2-DAY18-HoXuanHung-2A202603062-DomainGapAugmentation
Noi train va thiet bi (CPU/GPU): Google Colab, GPU device 0

## 1. Du lieu va ra nhan

Toi da ra nhan thu cong 24 anh that dung de danh gia va 30 anh that dung de train. Tap test co 112 box, gom 91 car va 21 person. Tap train co 146 box, gom 136 car va 10 person. Hai file XML da ra nhan duoc luu tai `results/test_labels.xml` va `results/train_labels.xml`; cac anh minh hoa sau khi chuyen sang YOLO nam tai `results/test_labels.jpg` va `results/train_labels.jpg`. Cac truong hop kho chu yeu la person rat nho, bi che hoac dung gan xe; quy tac la chi giu phan nhin thay va loai vat the qua nho.

## 2. Baseline va domain gap

Ket qua duoi day duoc doc tu cac file JSON do Colab tao ra. AP50 duoc tinh tren cung 24 anh that va 24 anh synthetic theo protocol cua lab.

Domain gap (diem AP50): 95.5 - 34.2 = -61.3.

| Baseline | AP50 that | AP50 car (anh that) | AP50 person (anh that) | AP50 synth |
|---|---:|---:|---:|---:|
| real_only | 41.2 | 69.1 | 13.4 | 87.0 |
| synth_only | 34.2 | 44.5 | 24.0 | 95.5 |

Mo hinh synth_only co ket qua rat cao tren anh synthetic nhung giam con 34.2 AP50 tren anh that. Chenh lech nay cho thay domain gap ro rang: anh synthetic co phong cach, anh sang va phan bo vat the khac anh that. Tren anh that, synth_only chi tim dung 28/91 car va 5/21 person; mot so vat the nho hoac bi che bi bo sot. Anh minh hoa cac du doan va miss nam tai `results/synth_only_misses.jpg`.

## 3. Qua trinh thu nghiem

Baseline `real_only` dung 30 anh that, 400 iterations, imgsz 480 va freeze 10. Baseline `synth_only` dung 448 anh synthetic voi cung cau hinh. Thu nghiem `thu1` giu 30 anh that va them 200 anh synthetic, khong bat augmentation, voi 400 iterations, imgsz 480 va freeze 10. Gia thuyet la mot luong synthetic vua phai se bo sung bien doi va vat the, nhung van giu neo domain tu anh that.

Ket qua `thu1` tren anh that la 51.6 AP50, cao hon `real_only` 10.4 diem; AP50 car tang tu 69.1 len 75.5 va AP50 person tang tu 13.4 len 27.7. Tren anh synthetic, `thu1` dat 99.6 AP50. Anh batch va miss duoc luu tai `results/thu1_batch.jpg` va `results/thu1_misses.jpg`. Do thoi gian thuc nghiem, goi ket qua hien co moi mot cau hinh tron ngoai hai baseline; chua du bo bon thu nghiem bat buoc trong rubric.

## 4. Ket qua va ket luan

Trong cac cau hinh da chay, `thu1` la lua chon tot nhat cho anh that: AP50 51.6, recall 61.6 va precision 79.3. So voi `real_only`, viec them 200 anh synthetic tang AP50 chung 10.4 diem, tang car 6.4 diem va tang person 14.3 diem. Dieu nay ung ho viec tron synthetic voi anh that thay vi chi hoc synthetic. Tuy nhien, ket luan ve so luong synthetic va augmentation nang cao chua chac chan vi chua co cac thu nghiem 100 anh, augmentation don gian va augmentation nang cao. Buoc tiep theo la chay them cac cau hinh do, sau do chon cau hinh co AP50 anh that cao nhat tren cung bo 24 anh.
