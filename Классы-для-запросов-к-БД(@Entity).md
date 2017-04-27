Для работы с БД принято использовать DAO-классы с аннотацией @Repository. Эти классы мы создали в пакете dal (data access logic), они отвечают за сохранение, удаление и поиск информации в БД. Для каждой сущности @Entity создается свой DAO-класс. Например для сущности Author имеем DAO-класс AuthorDaoImpl.java. Кроме DAO-класса по спецификации Spring-а необходимо создать DAO-интерфейс для доступа к этому классу AuthorDao.java. Интерфейс будет содержать список реализуемых методов, а класс - реализацию (описание) этих методов.
```java
public interface AuthorDao{

}
```

```java
@Repository
public class AuthorDaoImpl implements AuthorDao{

}
```


Рассмотрим два подхода к реализации запросов к БД:
* Через бин `private SessionFactory sessionFactory;`
* Через бин `private DataSource dataSource;`

### Запросы к БД через SessionFactory