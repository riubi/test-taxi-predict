# Прогноз заказов такси

Ruslan Papina

Проект про "Чётенькое такси": по истории заказов в аэропортах надо предсказать число заказов на следующий час. Условие такое: RMSE на test не больше 48, test - последние 10% данных.

## Что где

- `taxi_forecast.ipynb` - всё решение: ресемплинг по часу, анализ ряда, признаки, модели, проверка на test
- `datasets/taxi.csv` - данные, число заказов в столбце `num_orders`
- `requirements.txt` - зависимости

## Результаты

После ресемплинга по часу осталось 4416 точек без пропусков. У ряда растущий тренд, сильная суточная сезонность и недельный цикл.

Признаки: час, день недели, день, лаги от 1 до 168 часов и скользящее среднее за 24 часа со сдвигом на 1.

Сравнивал LinearRegression, DecisionTree, RandomForest и LightGBM. На валидации LinearRegression и LightGBM почти равны, RMSE около 29.0. Взял LightGBM (`learning_rate=0.1, n_estimators=200, max_depth=10`), дообучил на train + valid, на test RMSE 36.7. Самый важный признак у бустинга - недельный лаг 168.

## Как запустить

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter nbconvert --to notebook --execute taxi_forecast.ipynb
```

Или просто открыть `taxi_forecast.ipynb` в Jupyter и выполнить все ячейки.
