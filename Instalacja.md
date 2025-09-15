# ⚙️ Instalacja Radiozaura

## 1. Wersja Python (źródło)
1. Pobierz repozytorium:  
   ```bash
   git clone https://github.com/<twoj_login>/radiozaur.git
cd radiozaur
pip install -r requirements.txt
python radiozaur.py

### 2. Wersja EXE (Windows)
Pobierz plik Radiozaur.exe z Releases.
Upewnij się, że w systemie jest dostępny mpv.exe (można pobrać z https://mpv.io/).
Umieść mpv.exe w tym samym katalogu co Radiozaur.exe.
Uruchom Radiozaur.exe.

#### 3. Kompilacja własna (za pomocą Nuitka)
Możesz samodzielnie zbudować plik EXE:
nuitka --onefile --enable-plugin=tk-inter --windows-icon-from-ico=radiozaur.ico --windows-console-mode=disable radiozaur.py


