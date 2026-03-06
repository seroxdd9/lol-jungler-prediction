# LoL Jungler Tahmini

League of Legends'da summoner spell'lerine bakarak hangi oyuncunun jungler olduğunu tahmin eden makine öğrenmesi projesi.

## Proje Hakkında
- 51,490 maç, 514,900 oyuncu kaydı kullanıldı
- Smite büyüsü (spell ID=11) jungler tespiti için kullanıldı
- 3 farklı algoritma karşılaştırıldı (Decision Tree, Random Forest, XGBoost)
- Random Forest hiperparametre optimizasyonu ile %91 doğruluk elde edildi

## Kullanılan Teknolojiler
- Python
- Pandas, NumPy, Matplotlib, Seaborn
- Scikit-learn, XGBoost, SMOTE
- Kaggle (veri seti: datasnaek/league-of-legends)
