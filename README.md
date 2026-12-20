# Синтез изображений дорожного знака по разметке видеоряда и сравнение моделей YOLOv8-seg при малой обучающей выборке

Н. А. Сидорова, Р. Н. Садеков · НИТУ МИСИС

Статья посвящена переносу геометрии реального знака парковки на другие кадры поездки. По одному графическому шаблону сформированы синтетические изображения предупреждающего знака и полигональная разметка. Сопоставлены три варианта YOLOv8-seg.

[Открыть статью в PDF](article.pdf) · [Исходный текст](article.tex)

## Материалы исследования

<!-- HF -->
- [Данные и разметка](https://huggingface.co/datasets/CreativeFlow/road-sign-synthesis)
- [Код и журналы экспериментов](https://github.com/nasidorova/road-sign-code)
<!-- END HF -->

## Сборка

В корневом каталоге запустите `tectonic article.tex`. В GitHub Actions откройте последний запуск Build и скачайте артефакт article.pdf. Файл example/example.tex содержит эталонный пример кафедры.

Класс [misisarticle.cls](misisarticle.cls) сохранён без изменений из [шаблона кафедры](https://github.com/sadekovlar/misis-article-latex). Описание приведено в [TEMPLATE.md](TEMPLATE.md). На Windows используется Times New Roman, в Linux при его отсутствии предусмотрен Liberation Serif.
