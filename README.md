# telegram_bot для чего-нибудь
## виртуальное окружение 
python -m venv venv  
.\venv\Scripts\activate надо активировать  
если ошибка ввести Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass потом активировать  
## скачать библиотеку  
pip install python-telegram-bot --upgrade  
## скачать все файлы
pip install -r requirements.txt  
## посмотреть все файлы  
python -m  pip freeze  
## загрузить все библиотеки в файл  
python -m pip freeze > requirements.txt 
## показывает нужный интерпритатор
python -c "import sys; print(sys.executable)"
