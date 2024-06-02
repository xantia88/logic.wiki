# Установка Prolog

## Windows
  - скачать дистрибутив https://www.swi-prolog.org/download/stable/bin/swipl-9.2.5-1.x64.exe.envelope
  - (рекомендуется) установить WSL (Windows Subsystem for Linux) и следовать инструкциям установки для Linux

## Linux
```
  sudo apt-add-repository ppa:swi-prolog/stable
  sudo apt-get update
  sudo apt-get install swi-prolog
```
## MacOS
```
  brew install swi-prolog
```
После установки не требуется дополнительной настройки. 

# Запуск Prolog

Из командной строки или терминала, в том числе в любой IDE:  
```
  swipl
```
Или:
```
  swipl -f filename
```
где filename - текстовый файл с инструкциями Prolog, содержащий базу знаний

Для выхода из Prolog введите команду halt. (Каждая команда заканчивается точкой) 
```
  halt.
```