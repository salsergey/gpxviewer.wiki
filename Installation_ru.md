## Готовые сборки

Самый простой способ начать использовать GPX Viewer — это установить готовую сборку для вашей системы.

  * Пакеты для нескольких дистрибутивов **Linux** доступны на openSUSE Build Service. Предпочитающие стабильность могут использовать [стабильную](https://software.opensuse.org/download.html?project=home%3Asergeyopensuse%3Agpxviewer&package=gpxviewer-stable) сборку, остальные могут попробовать [последнюю разрабатываемую](https://software.opensuse.org/download.html?project=home%3Asergeyopensuse%3Agpxviewer&package=gpxviewer-hg) версию.
  * Установщики для **Windows** доступны в разделе [загрузок](https://github.com/salsergey/gpxviewer/releases). Установщики должны работать в Windows Vista и более новых версиях операционной системы. Python3 и другие зависимости, необходимые для запуска GPX Viewer включены в установщики. Тем не менее, в некоторых случаях может потребоваться установить [обновление Windows](https://support.microsoft.com/en-us/kb/2999226).

## Сборка из исходников

Убедитесь, что у вас установлены все зависимости:

  * Python3
  * PyQt5
  * QCustomPlot_PyQt5 для Python
  * Setuptools

Под Linux можно использовать менеджер пакетов или установить зависимости вручную (подробнее о QCustomPlot_PyQt5 [здесь](https://github.com/salsergey/QCustomPlot-PyQt)). Для пользователей Windows доступен только последний способ. В этом случае нужно установить Python3 с [официального сайта](https://www.python.org) и использовать _pip_ для установки других пакетов с Python Package Index:

`pip install PyQt5 QCustomPlot_PyQt5 setuptools`

Загрузите исходники GPX Viewer [отсюда](https://github.com/salsergey/gpxviewer/releases) или скачайте последнюю разрабатываемую версию. Затем выполните команду

`python3 setup.py install`

из директории с исходниками для установки GPX Viewer. Под Linux будет установлен исполняемый файл **gpxv** и создана запись _GPX Viewer_ в меню запуска приложений. Под Windows исполняемый файл **gpxv.exe** будет расположен в подпапке _Scripts_ в папке, куда установлен Python.