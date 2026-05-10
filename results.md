# 1.  model: XGBoost with GPU support, with the following parameters:
    'objective': 'multi:softprob',     # was: 'multiclass'                           
    'num_class': len(le.classes_),                                                                                                                                      
    'eval_metric': 'mlogloss',         # was: 'metric': 'multi_logloss'
    'learning_rate': 0.03


Early stopped on 750 round.
Val macro F1: 0.9269899457368658
              precision    recall  f1-score   support

      Ground       0.99      0.99      0.99   1380389
     Low veg       0.94      0.82      0.88    271915
     Med veg       0.85      0.98      0.91    139659
    High veg       0.98      0.91      0.94    720217
    Building       0.94      0.97      0.96    919038
       Water       0.96      0.97      0.96     87997
        Road       0.82      0.90      0.86    292049

    accuracy                           0.95   3811264
   macro avg       0.92      0.93      0.93   3811264
weighted avg       0.95      0.95      0.95   3811264


2. model: XGBoost with added parameters:
    'max_depth': 8,           # was default 6
    'min_child_weight': 1,
    'subsample': 0.8,
    'colsample_bytree': 0.8,



|              |   precision |   recall |   f1-score |          support |
|:-------------|------------:|---------:|-----------:|-----------------:|
| Ground       |       0.988 |    0.986 |      0.987 |      1.38039e+06 |
| Low veg      |       0.93  |    0.832 |      0.878 | 271915           |
| Med veg      |       0.854 |    0.976 |      0.91  | 139659           |
| High veg     |       0.977 |    0.914 |      0.945 | 720217           |
| Building     |       0.941 |    0.971 |      0.956 | 919038           |
| Water        |       0.966 |    0.951 |      0.959 |  87997           |
| Road         |       0.814 |    0.894 |      0.852 | 292049           |
| accuracy     |       0.95  |    0.95  |      0.95  |      0.95        |
| macro avg    |       0.924 |    0.932 |      0.927 |      3.81126e+06 |
| weighted avg |       0.952 |    0.95  |      0.95  |      3.81126e+06 |

test 
|              |   precision |   recall |   f1-score |          support |
|:-------------|------------:|---------:|-----------:|-----------------:|
| Ground       |       0.99  |    0.991 |      0.99  |      1.18715e+06 |
| Low veg      |       0.872 |    0.806 |      0.838 | 241907           |
| Med veg      |       0.772 |    0.898 |      0.83  |  54941           |
| High veg     |       0.98  |    0.961 |      0.971 | 763612           |
| Building     |       0.943 |    0.969 |      0.956 | 667928           |
| Water        |       0.99  |    0.78  |      0.873 | 505201           |
| Road         |       0.447 |    0.8   |      0.574 | 143420           |
| accuracy     |       0.929 |    0.929 |      0.929 |      0.929       |
| macro avg    |       0.857 |    0.887 |      0.862 |      3.56416e+06 |
| weighted avg |       0.946 |    0.929 |      0.933 |      3.56416e+06 |




# 1. [256, 128, 64], dropout 0.2, lr schedule, batch 4096

123/123 - 6s - 52ms/step - accuracy: 0.7777 - loss: 0.3977 - val_accuracy: 0.7935 - val_loss: 0.5161 - learning_rate: 1.0000e-03

# the same, but took f1 metrics and keras.optimizers.Adam(learning_rate=1e-3)

f1_macro: 0.8100 - loss: 0.2843 - val_f1_macro: 0.9005 

# 3. fixed bags

123/123 - 7s - 58ms/step - f1_macro: 0.7353 - loss: 0.2824 - val_f1_macro: 0.8659 - val_loss: 0.3255 - learning_rate: 1.9531e-06


Test macro F1: 0.8408250951713533
              precision    recall  f1-score   support

      Ground       0.93      0.84      0.88   1187152
     Low veg       0.95      0.69      0.80    241907
     Med veg       0.76      0.91      0.83     54941
    High veg       0.98      0.98      0.98    763612
    Building       0.98      0.97      0.97    667928
       Water       0.98      0.94      0.96    505201
        Road       0.33      0.80      0.47    143420

    accuracy                           0.90   3564161
   macro avg       0.84      0.87      0.84   3564161
weighted avg       0.93      0.90      0.91   3564161


Of points predicted as Road, GT class breakdown:
2     183485
11    115098
3      30994
9      20021
4        216
6        160
Name: count, dtype: int64
               precision    recall  f1-score   support

Surface(2∪11)       0.93      0.99      0.96   1330572
      Low veg       0.95      0.69      0.80    241907
      Med veg       0.76      0.91      0.83     54941
     High veg       0.98      0.98      0.98    763612
     Building       0.98      0.97      0.97    667928
        Water       0.98      0.94      0.96    505201

     accuracy                           0.95   3564161
    macro avg       0.93      0.91      0.92   3564161
 weighted avg       0.96      0.95      0.95   3564161


 # 4. [512, 256, 128, 64], dropout 0.1, batch 4096, seed 42, 500k subsample

77 epochs 7s - 56ms/step - f1_macro: 0.8564 - loss: 0.1793 - val_f1_macro: 0.9202 - val_loss: 0.1816 - learning_rate: 3.1250e-05

Test macro F1: 0.8844486655826396
              precision    recall  f1-score   support

      Ground       0.97      0.97      0.97   1187152
     Low veg       0.95      0.79      0.86    241907
     Med veg       0.77      0.91      0.83     54941
    High veg       0.98      0.98      0.98    763612
    Building       0.98      0.97      0.98    667928
       Water       0.99      0.91      0.95    505201
        Road       0.51      0.80      0.63    143420

    accuracy                           0.94   3564161
   macro avg       0.88      0.90      0.88   3564161
weighted avg       0.95      0.94      0.95   3564161


Of points predicted as Road, GT class breakdown:
11    114687
9      39592
2      36440
3      31962
4        260
6         64
5          1
Name: count, dtype: int64
               precision    recall  f1-score   support

Surface(2∪11)       0.94      0.99      0.96   1330572
      Low veg       0.95      0.79      0.86    241907
      Med veg       0.77      0.91      0.83     54941
     High veg       0.98      0.98      0.98    763612
     Building       0.98      0.97      0.98    667928
        Water       0.99      0.91      0.95    505201

     accuracy                           0.96   3564161
    macro avg       0.93      0.92      0.93   3564161
 weighted avg       0.96      0.96      0.96   3564161

 5. [512, 256, 128, 64], dropout 0.1, batch 4096, seed 42, 2M subsample

 489/489 - 12s - 25ms/step - f1_macro: 0.8668 - loss: 0.1534 - val_f1_macro: 0.9311 - val_loss: 0.1618 - learning_rate:          
  2.5000e-04

  Test macro F1: 0.9070506432438897
              precision    recall  f1-score   support

      Ground       0.98      0.99      0.98   1187152
     Low veg       0.94      0.83      0.88    241907
     Med veg       0.79      0.91      0.84     54941
    High veg       0.98      0.98      0.98    763612
    Building       0.98      0.97      0.98    667928
       Water       0.99      0.94      0.96    505201
        Road       0.64      0.82      0.72    143420

    accuracy                           0.96   3564161
   macro avg       0.90      0.92      0.91   3564161
weighted avg       0.96      0.96      0.96   3564161