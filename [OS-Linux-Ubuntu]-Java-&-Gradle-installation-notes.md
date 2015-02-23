## Java & Gradle в Ubuntu (взято из [статьи](http://www.aboutme.by/2012/11/java-gradle-ubuntu.html))

### Для установки Java, необходимо:
1. Cкачать архив с JDK c сайта компании [Oracle](http://www.oracle.com/technetwork/java/javase/downloads/index.html);
2. Распаковать архив в какой либо каталог. Например: `/home/ilya/soft/jdk`
3. Создать в каталоге `/usr/local/` символическую ссылку с именем `java` на каталог, где находится распакованный архив с JDK: 
`sudo ln -s ~/soft/jdk/jdk1.7.0_04/ java`
4. Добавить системные переменные в /etc/environment:
`sudo gedit /etc/environment`
и добавляем строки: 
  * PATH="...:$JAVA_HOME/bin"
  * JAVA_HOME="/usr/local/java"
5. Обновить конфигурацию: `source /etc/environment`
6. Создать символические ссылки на файлы каталога: `sudo ln -sf /usr/local/java/bin/* /usr/bin/`
7. Открываем новый терминал и тестируем: 

> `java -version`
```bash
java version "1.7.0_09"
Java(TM) SE Runtime Environment (build 1.7.0_09-b05)
Java HotSpot(TM) Client VM (build 23.5-b02, mixed mode)
```


### Для установки Gradle, необходимо:
1. Скачать архив c Gradle с [gradle.org](http://www.gradle.org/downloads)
2. Распаковать архив в какой либо каталог: `/home/ilya/soft/gradle/` 
3. Создать в каталоге `/usr/local/` символическую ссылку с именем `gradle` на каталог, где находится распакованный архив с Gradle: `sudo ln -s ~/soft/gradle/gradle-1.2/ gradle`
4. Добавить системные переменные в /etc/environment: `sudo gedit /etc/environment`
и добавляем строки:
  * PATH="...:$GRADLE_HOME/bin"
  * GRADLE_HOME="/usr/local/gradle"
5. Обновить конфигурацию: `source /etc/environment`
6. Создать символические ссылки на файлы каталога /usr/local/gradle/bin в /usr/bin:
`sudo ln -sf /usr/local/gradle/bin/* /usr/bin/`
7. Открываем новый терминал и тестируем: `gradle -v`

### Изменения используемой версии Java или Gradle 
Необходимо просто обновить символическую ссылку в каталоге /usr/local указав путь к каталогу с необходимой версией, выполнил одну из команд:
```bash
sudo ln -sfn [путь_к_каталогу_с_необходимой_версией_JDK] java
sudo ln -sfn [путь_к_каталогу_с_необходимой_версией_Gradle] gradle
```

Например: мне необходимо использовать, как текущую,  версию jdk1.7.0_04. вместо jdk1.7.0_09. Для этого необходимо скачать версию jdk1.7.0_04 и распаковать ее в /home/ilya/soft/jdk, а затем обновить символическую ссылку в /usr/local.

Выведем текущую версию Java: 
> `java -version`
```bash
java version "1.7.0_09"
Java(TM) SE Runtime Environment (build 1.7.0_09-b05)
Java HotSpot(TM) Client VM (build 23.5-b02, mixed mode)
```

Меняем использую версию. Для этого выполняю текущую команду в каталоге /usr/local:

`sudo ln -sfn ~/Soft/jdk/jdk1.7.0_04/ java`

И снова выведем версию Java: 

> `java -version`
```bash
java version "1.7.0_04"
Java(TM) SE Runtime Environment (build 1.7.0_04-b20)
Java HotSpot(TM) Client VM (build 23.0-b21, mixed mode)
```

Описанный выше метод, позволяет быстро установить Java и Gradle в Ubuntu, а так же позволяет гибко менять текущую используемую версию. Может использовать не только для установки Java и Gradle, но и для установки другого программного обеспечения.


**30.11.2012, [оригинал статьи](http://www.aboutme.by/2012/11/java-gradle-ubuntu.html)**