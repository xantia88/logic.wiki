
Prolog является языком программирования, у него есть множество реализаций, при этом есть реализации специфичные для работы с хранилищами данных (например Datalog, разработанный Google и нацеленный на специальные задачи в рамках Data Science), а есть общие реализации, например GNU Prolog или SWI Prolog. Есть библиотеки, реализующие Prolog на конкретных языках программирования, например Java или Python, но это экспериментальные проекты, причем использование подобных библиотек часто приводит к тому, что разработчик пытается при обработке данных решать логические задачи, вместо того, что бы построить правильную модель.

В проекте используется реализация SWI Prolog,т.к. она бесплатная, свободно-распространяемая (open source), имеет активное сообщество в интернет и множество документации в виде форумов, статей и книг. Его не нужно настраивать, достаточно просто установить в операционную систему, инструкции ниже.

# Windows

  - скачать дистрибутив https://www.swi-prolog.org/download/stable/bin/swipl-9.2.5-1.x64.exe.envelope
  - (рекомендуется) установить WSL (Windows Subsystem for Linux, [инструкция](https://learn.microsoft.com/ru-ru/windows/wsl/install)) и следовать инструкциям установки для Linux

# Linux

```
  sudo apt-add-repository ppa:swi-prolog/stable
  sudo apt-get update
  sudo apt-get install swi-prolog
```

# MacOS

```
  brew install swi-prolog
```

# Запуск

После установки, для запуска CLI (Command Line Interface) из коммандной строки наберите:  

```
  swipl
```

Для выхода из Prolog введите команду halt. В Prolog каждая команда заканчивается точкой. 

```
  halt.
```

Ниже скрин:

![image](https://github.com/xantia88/logic/assets/52062122/8d092935-1faa-447b-afaf-1bd1308cae0a)

Похоже на Python, только там для запуска используются команды python3 и exit() соотвественно. 

![image](https://github.com/xantia88/logic/assets/52062122/9055ce05-c153-4ef7-b93b-1a4faef3850b)

# Ссылки 
  
  Основной сайт  
  https://www.swi-prolog.org/

  Среда для web  
  https://swish.swi-prolog.org/

  Хорошая книга:  
  Язык PROLOG (Пролог): алгоритмы искусственного интеллекта, Иван Братко  
  https://www.williamspublishing.com/Books/978-5-8459-0664-9.html