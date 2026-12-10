# december_dataset_training_sferon
December 2026 UAV Dataset &amp; Model Training — Development of a newly curated UAV image dataset and YOLO-based object detection model training Model: Ultralytics YOLO11 · 100 epoch · eğitim süresi ≈ 101 dk (Kaggle)
| Metrik | En iyi model (epoch 87, best.pt) | Son epoch (100) |
| mAP@0.5 | 0.972 | 0.963 |
| mAP@0.5:0.95 | 0.662 | 0.659 |
| Precision | 0.953 | 0.951 |
| Recall | 0.960 | 0.957 |



Görüntü sayısı
5.607 toplam (train 4.518, valid 564, test 525)

Etiket formatı
YOLO (txt)

Etiketleme aracı
[LabelImg / Roboflow / CVAT]

Train / Val / Test 
4.518  / 564 / 525
Veri seti gizlidir ve bu repoda paylaşılmamaktadır.
Boyut: 5.607 görüntü (4.518 train / 564 valid / 525 test), tek sınıf: `iha`.

Gözlemler:
Eğitim boyunca kayıplar düzenli düştü (train box loss 1.41 → 0.87, cls loss 2.21 → 0.39),
validation kaybı da son epoch'larda stabil kaldı; belirgin bir overfitting görülmedi. Tespit başarısı yüksek, ancak sıkı IoU eşiklerinde lokalizasyon hassasiyeti daha düşük; daha fazla veri ve augmentation ile iyileştirilebilir. Not: 87. epoch'tan sonra metrikler artmadı, platoya girmiş; bu da eğitimin yeterli sürdüğünü gösterir. 100 epoch yeterlidir.
