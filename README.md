# Water Quality Adaptive Forecasting
 
## Опис
Відтворюваний pipeline для порівняння базових та адаптивних
моделей прогнозування фізико-хімічних показників якості води.
 
## Вимоги
Python 3.9, Git, DVC 3.0, Docker; залежності з requirements.txt.
 
## Встановлення
 git clone https://github.com/inthedark2/lab6.git
 cd water-quality-research
 pip install -r requirements.txt
 dvc pull
 
## Дані
Очікувані поля: timestamp, sensor_id, ph, do_mg_l,
turbidity_ntu, conductivity_us_cm, temp_c.
Джерело, версія, ліцензія та обмеження доступу мають бути описані.
 
## Запуск
 python src/prepare.py
 python src/train.py
 mlflow ui --host 127.0.0.1 --port 5000
 
## Відтворення
Використати відповідний Git commit і DVC version, потім
запустити Docker image з тією ж конфігурацією.
 
## Результати
Метрики MAE, RMSE, R2, часові вікна, довірчі інтервали
та результати статистичних тестів зберігаються у reports/.