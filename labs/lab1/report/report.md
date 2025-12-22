---
## Front matter
title: "Отчёт по лабораторной работе №1"
subtitle: "Julia. Установка и настройка. Основные принципы."
author: "Гэинэ Андрей НФИбд-02-22"

## Generic otions
lang: ru-RU
toc-title: "Содержание"

## Bibliography
bibliography: bib/cite.bib
csl: pandoc/csl/gost-r-7-0-5-2008-numeric.csl

## Pdf output format
toc: true # Table of contents
toc-depth: 2
lof: true # List of figures
lot: true # List of tables
fontsize: 12pt
linestretch: 1.5
papersize: a4
documentclass: scrreprt
## I18n polyglossia
polyglossia-lang:
  name: russian
polyglossia-otherlangs:
  name: english
## I18n babel
babel-lang: russian
babel-otherlangs: english
## Fonts
mainfont: Arial
romanfont: Arial
sansfont: Arial
monofont: Arial
mainfontoptions: Ligatures=TeX
romanfontoptions: Ligatures=TeX
sansfontoptions: Ligatures=TeX,Scale=MatchLowercase
monofontoptions: Scale=MatchLowercase,Scale=0.9
## Biblatex
biblatex: true
biblio-style: "gost-numeric"
biblatexoptions:
  - parentracker=true
  - backend=biber
  - hyperref=auto
  - language=auto
  - autolang=other*
  - citestyle=gost-numeric
## Pandoc-crossref LaTeX customization
figureTitle: "Рис."
tableTitle: "Таблица"
listingTitle: "Листинг"
lofTitle: "Список иллюстраций"
lotTitle: "Список таблиц"
lolTitle: "Листинги"
## Misc options
indent: true
header-includes:
  - \usepackage{indentfirst}
  - \usepackage{float} # keep figures where there are in the text
  - \floatplacement{figure}{H} # keep figures where there are in the text
---

# Цель работы

Основная цель работы — подготовить рабочее пространство и инструментарий для
работы с языком программирования Julia, на простейших примерах познакомиться
с основами синтаксиса Julia.

# Задание

1. Установите под свою операционную систему Julia, Jupyter.
2. Используя Jupyter Lab, повторите примеры.
3. Выполните задания для самостоятельной работы.

# Выполнение лабораторной работы

Установил Julia 

![УСтановка Julia](image/1.png)

Установил доп пакет IJulia 

![Установка IJulia](image/2.png)

Документация по read и ее использование

![Документация по read и ее использование](image/3.png)

Документация по readline и ее использование 

![Документация по readline и ее использование](image/4.png)

Документация по readlines и ее использование 

![Документация по readlines и ее использование](image/5.png)

Документация по readlm и ее использование 

![Документация по readlm и ее использование](image/6.png)

Документация по print и ее использование 

![Документация по print и ее использование](image/7.png)

Документация по println и ее использование 

![Документация по println и ее использование](image/8.png)

Документация по show и ее использование 

![Документация по show и ее использование](image/9.png)

Документация по write и ее использование 

![Документация по write и ее использование ](image/10.png)

Использование вышеперечисленных утилит

![Использование вышеперечисленных утилит](image/11.png)

Операции с разными типами данных в Julia

![Операции с разными типами данных в Julia](image/12.png)

Арифметика, сравнение и логика в Julia

![Арифметика, сравнение и логика в Julia](image/13.png)

Операции с матрицами в Julia

![Операции с матрицами в Julia](image/14.png)

# Выводы

Подготовил рабочее пространство и инструментарий для
работы с языком программирования Julia, на простейших примерах познакомился
с основами синтаксиса Julia.

# Список литературы
1. Julia 1.5 Documentation. — 2020. — URL: https://docs.julialang.org/en/v1/.
2. Klok H.,Nazarathy Y. Statistics with Julia: Fundamentals for Data Science,Machine Learning
and Artificial Intelligence. — 2020. — URL: https://statisticswithjulia.org/.
3. Ökten G. First Semester in Numerical Analysis with Julia. — Florida State University, 2019. —
DOI: 10.33009/jul.
4. Антонюк В. А. Язык Julia как инструмент исследователя. — М. : Физический факультет
МГУ им. М. В. Ломоносова, 2019.
5. Шиндин А. В. Язык программирования математических вычислений Julia. Базовое
руководство. — Нижний Новгород : Нижегородский госуниверситет, 2016.