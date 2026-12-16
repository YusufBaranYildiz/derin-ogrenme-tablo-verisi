# Derin Öğrenme ile Regresyon ve Sınıflandırma

Beton basınç dayanımını tahmin eden bir yapay sinir ağıyla tablo verisinde regresyon ve sınıflandırma akışlarını kuran, Titanic verisinde ise aşırı öğrenmeyi dropout ve erken durdurma ile inceleyen bir derin öğrenme projesi. Geleneksel makine öğrenmesi modelleri aynı veri bölünmeleriyle karşılaştırma amacıyla kullanılır.

## Projeler

### Beton basınç dayanımı

[beton-basinc-dayanimi.ipynb](beton-basinc-dayanimi.ipynb) çalışmasında `Cement`, `Slag`, `FlyAsh`, `Water`, `Plasticizer`, `CoarseAgg`, `FineAgg` ve `Age` özelliklerinden `Strength` değeri tahmin edilir.

- Regresyonda CatBoost yaklaşık `R² = 0,94`, XGBoost `R² ≈ 0,92` sonucunu verir. Keras tabanlı yapay sinir ağı aynı karşılaştırmada daha güçlü sonuç veren ağaç modellerinin gerisinde kalır.
- Sınıflandırma bölümünde en iyi klasik model `GradientBoostingClassifier` ve doğruluk değeri yaklaşık `%88,3` olur. Küçük ve dengesiz tablo verilerinde ağaç tabanlı yöntemler güçlü bir başlangıç noktası sağlar.

### Titanic ile derin öğrenme ve aşırı öğrenme

[titanic-derin-ogrenme.ipynb](titanic-derin-ogrenme.ipynb) çalışmasında yoğun katmanlar, dropout ve erken durdurma içeren bir sinir ağı kurulur. Eğitim doğruluğu `%92-93` seviyesine yaklaşırken doğrulama doğruluğu `%84-88` bandında kalır. Eğitim ve doğrulama kayıplarının ayrışması aşırı öğrenmeyi görünür kılar, `EarlyStopping` ise en iyi doğrulama ağırlıklarını geri yükler.

## Dosyalar

| Dosya | Açıklama |
| --- | --- |
| [beton-basinc-dayanimi.ipynb](beton-basinc-dayanimi.ipynb) | Özellik mühendisliği, klasik modeller, Keras yapay sinir ağı, regresyon ve sınıflandırma |
| [titanic-derin-ogrenme.ipynb](titanic-derin-ogrenme.ipynb) | Titanic için sinir ağı, dropout, erken durdurma ve öğrenme eğrileri |

## Veri Seti

| Beklenen dosya | Açıklama |
| --- | --- |
| `Concrete_Data.xls` | Beton özellikleri ve basınç dayanımı |
| `ttrain.csv`, `ttest.csv` | Titanic eğitim ve test ayrımı |

Titanic çalışması Kaggle Titanic yarışmasındaki standart `train.csv` ve `test.csv` dosyalarının `ttrain.csv` ve `ttest.csv` adlarıyla kullanıldığı düzene sahip. Veri dosyaları depoya eklenmedi. Notebookları yeniden çalıştırmak için ilgili dosyaları depo köküne koymak yeterli.

## Kurulum ve Çalıştırma

```powershell
python -m pip install pandas numpy scikit-learn xgboost catboost tensorflow xlrd matplotlib seaborn jupyter
jupyter notebook
```
