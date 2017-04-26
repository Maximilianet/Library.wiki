Spring контекст
Spring - это очень популярный фреймворк, позволяющий упростить создание java-приложений. Основная концепция данного фреймворка - создание контекста приложения, то есть некой виртуальной области памяти, в которой будет храниться все то, что нужно для работы нашему приложению. В основном в контексте хранятся бины , которые являются java-объектами некоторых классов. Основное отличие бина от обычного экземпляра класса - это то, что бин создается при запуске приложения, существует в контексте (контейнере), и ждет пока его оттуда достанут и как-то используют. Как только бин перестает использоваться он не удаляется, он снова возвращается в контекст-контейнер. Это позволяет экономить очень много памяти и не писать бесконечные new для создания нужных объектов. Эти объекты уже созданы и ждут пока их достанут из контекста.
Структура файла с описанием контекста
Вверху идет шапка контекста с описанием настроек xml-тегов. Сильно разбираться в ней смысла нет. Шапка стандартная почти для всех spring-java приложений.
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:aop="http://www.springframework.org/schema/aop"
       xmlns:tx="http://www.springframework.org/schema/tx" xmlns:bean="http://www.springframework.org/schema/cache"
       xmlns:context="http://www.springframework.org/schema/context"
       xsi:schemaLocation=
               "http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd
               http://www.springframework.org/schema/context
         http://www.springframework.org/schema/context/spring-context-3.0.xsd
		http://www.springframework.org/schema/aop http://www.springframework.org/schema/aop/spring-aop-4.0.xsd
		http://www.springframework.org/schema/tx http://www.springframework.org/schema/tx/spring-tx-4.0.xsd
		http://www.springframework.org/schema/cache http://www.springframework.org/schema/cache/spring-cache.xsd">

</beans>