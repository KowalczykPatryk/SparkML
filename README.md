# Spark ML – Bike Sharing

Jeden klaster Spark 4.0.1 (master + dwa workery w Dockerze). JupyterLab i driver działają lokalnie na Ubuntu/Linux, nie w kontenerze. Workery mają po jednym rdzeniu i 1 GB pamięci dla executora. Zalecane minimum laptopa: 8 GB RAM. Wymagane Docker z Compose v2, Java 17 lub 21 i `uv`.

## 1. Uruchom klaster

W terminalu przejdź do katalogu zawierającego `compose.yaml` i uruchom:

```bash
mkdir -p data
chmod a+rx data
docker compose up -d
docker compose ps
```

Otwórz http://localhost:8080 – powinny być widoczne 2 workery w stanie ALIVE. W razie problemów: `docker compose logs -f master worker-1 worker-2`.

## 2. Uruchom notebook lokalnie

W tym samym katalogu:

```bash
sudo apt install openjdk-17-jdk
uv venv --python 3.11
uv pip install -r requirements.txt
uv run --no-project jupyter lab
```

Otwórz `SparkML_BikeSharing.ipynb` i wykonuj komórki po kolei. Notebook sam pobiera dane z UCI. Jeśli pobranie się nie powiedzie, pobierz [archiwum UCI](https://archive.ics.uci.edu/static/public/275/bike+sharing+dataset.zip), rozpakuj `hour.csv` do `data/` i ponów komórkę pobierania. Spark UI aplikacji jest domyślnie na http://localhost:4040 (dokładny adres wypisuje notebook).

**Ważne:** Compose i Jupyter muszą być uruchomione z tego samego katalogu, ponieważ `data` jest montowane w workerach pod identyczną ścieżką absolutną. Konfiguracja wykorzystuje `network_mode: host` na Linuxie. Porty 7077–7079 i 8080–8082 powinny być wolne. Jest to lokalne środowisko demonstracyjne.

## 3. Zatrzymaj klaster

Po wykonaniu końcowej komórki notebooka:

```bash
docker compose down
```

Dane pozostaną w katalogu `data`.
