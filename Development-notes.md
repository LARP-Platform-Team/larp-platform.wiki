# Заметки разработчикам

## Проблемы при развертывании
Если использовать Grails 2.4.4 и последнюю версию Java - можно получить ошибку  org.springsource.loaded.jvm.JVM : Problems copying method. Incompatible JVM?
Иснтрукции по исправлению:
https://github.com/spring-projects/spring-loaded/issues/98

## "Глобальные" переменные

В переменную params с помощью фильтра помещаются переменные game и character, содержащие экземпляры соотв. классов на основании алиасов из URL.

## Внешние настройки

Для большей универсальности решил использовать встроенную экстернализацию конфига: http://grails.github.io/grails-doc/2.3.7/guide/single.html#configExternalized

Шаблон для внешнего конфига - template-larp.platform.config.groovy в корне репозитория.

Если явно указана переменная среды `${appName}.config.location` (в нашем случае - `larp.platform.config.location`) - в ней должен содержаться путь к файлу - то приложение попытается загрузить файл по этому пути.

Если явно переменная не указана, то приложение ищет файл `${appName}.config.groovy` в своем **classpath**.

Статья насчет Томката: http://grails.asia/how-to-make-grails-use-an-external-properties-file-for-datasource-configuration

Команда для накатывания миграции: 
```
grails -Dgrails.env=dbmigr -Dlarp.platform.config.location=/home/storage/my/dev/larp-platform/larp.platform.config.groovy dbm-update
```

Плагин миграций: http://grails-plugins.github.io/grails-database-migration/docs/manual/guide/introduction.html

### Настройки для работы с H2 БД
На примере тестовой среды.
```
 test {
    org.quartz = ['jobStore.class': 'org.quartz.simpl.RAMJobStore']

    dataSource {
      driverClassName = "org.h2.Driver"
      dbCreate = "create-drop"
      url = "jdbc:h2:mem:testDb"
      dialect = null
      jndiName = null
    }
  }
```

## Tomcat JNDI
**server.xml**


```
<Connector ... URIEncoding="UTF-8" .../>
```


**context.xml**

Put [PostgreSQL Driver](https://jdbc.postgresql.org/) into  **<TOMCAT_HOME>/lib** folder.

```
<Resource name="larpDataSourceDevelopment" type="javax.sql.DataSource" auth="Container"
              username="larp_development" password="larp_development" driverClassName="org.postgresql.Driver"
              url="jdbc:postgresql://localhost:5432/larp_development" validationQuery="select 1" />

<Resource name="larpDataSourceTest" type="javax.sql.DataSource" auth="Container"
              username="larp_test" password="larp_test" driverClassName="org.postgresql.Driver"
              url="jdbc:postgresql://localhost:5432/larp_test" validationQuery="select 1" />

<Resource name="larpDataSourceProduction" type="javax.sql.DataSource" auth="Container"
              username="larp_production" password="larp_production" driverClassName="org.postgresql.Driver"
              url="jdbc:postgresql://localhost:5432/larp_production" validationQuery="select 1" />
```

## Стоит подумать про следующие плагины

* http://www.grails.org/plugin/spring-security-bcrypt

* http://www.grails.org/plugin/recaptcha-spring-security

* http://www.grails.org/plugin/bruteforce-defender

* http://www.grails.org/plugin/spring-security-vkontakte