# multi_model_NER_class
Multimodel for NER and classification

requirements_sprint.txt
pip install -r requirements_sprint.txt

1 - необходимо загрузить в папку data проекта исходный датасет (NEREL):
wget -O train.jsonl "https://huggingface.co/datasets/iluvvatar/NEREL/resolve/main/data/train.jsonl"
wget -O dev.jsonl "https://huggingface.co/datasets/iluvvatar/NEREL/resolve/main/data/dev.jsonl"
wget -O test.jsonl "https://huggingface.co/datasets/iluvvatar/NEREL/resolve/main/data/test.jsonl"
wget -O ent_types.jsonl "https://huggingface.co/datasets/iluvvatar/NEREL/resolve/main/ent_types.jsonl"
wget -O rel_types.jsonl "https://huggingface.co/datasets/iluvvatar/NEREL/resolve/main/rel_types.jsonl" 

2 - логи обучения модели сохраняются в папку logs проекта

3 - train\val на данных train.jsonl
Модель показала неплохое качество. Метрики:
NER: F1 (macro): 0.7393. Модель хорошо научилась распознавать сущности в тексте
CLS: F1 (micro): 0.8111; F1 (macro): 0.8002. Модель эффективно определяет типы отношений между сущностями

4 - тестирование на данных test.jsonl
Модель показала хорошее и стабильное качество. Метрики:
NER МЕТРИКИ (seqeval):
   F1 (macro):     0.7425
   Precision (macro): 0.7287
   Recall (macro):    0.7612

 CLS МЕТРИКИ (multilabel classification):
   F1 (micro):     0.7982
   F1 (macro):     0.7870
   Precision (micro): 0.7982
   Precision (macro): 0.7940
   Recall (micro):    0.7982
   Recall (macro):    0.7829

5 - эксперимент с динамической квантизацией инференса
Преимущества использования квантизированной модели: размер модели меньше на 23%, скорость выше на 0.12x, экономия памяти. НО качество и уверенность предстказания entities и relations снижается.