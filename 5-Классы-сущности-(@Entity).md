Классы, аннотированные как `@Entity`, - называются классами-сущностями и соответствуют таблицам в БД.

Для приложения `Library` создаем классы-сущности для таблиц `author` и `book` и помещаем в пакет dao (data access object). Для таблицы `author` получаем класс `User` с полями `id, firstName, lastName`. Для связи таблицы `author` с таблицей `book` используем поле `private Set books;`, но будет соответствовать тому, что у одного автора есть много произведений. 

```java
@Entity
public class Author { 
private Set books;
 private long id;
 private String firstName;
 private String lastName; 
}
```

Далее добавляем пустой конструктор (генерируется автоматически через сочетание клавиш Alt+Insert)

```java
public Author(){

}
```
и геттеры и сеттеры для всех полей класса author (генерируются автоматически через сочетание клавиш Alt+Insert)
```java
public long getId() { return id; }

public void setId(long id) {
    this.id = id;
}

@Column(name = "FIRST_NAME", nullable = false, unique = false)
public String getFirstName() {
    return firstName;
}

public void setFirstName(String first_name) {
    this.firstName = first_name;
}

@Column(name = "LAST_NAME", nullable = false, unique = false)
public String getLastName() {
    return lastName;
}

public void setLastName(String last_name) {
    this.lastName = last_name;
}

@OneToMany(fetch = FetchType.EAGER, mappedBy = "author")
public Set<Book> getBooks() {
    return books;
}

public void setBooks(Set<Book>books) {
    this.books = books;
}
```
Для описания соответствия между БД и java-классом добавляем аннотацию `@Table` именем класса и аннотацию `@Column` над геттерами полей.

* Для аннотации `@Table` указывается имя таблицы и имя схемы в БД `@Table(name = "AUTHOR", schema = "java_books")`

* Для аннотации `@Column` указывается имя колонки в БД name, обязательность заполнения `nullable` и уникальность поля `unique`

* Колонка, которая соответствует автоинкрементируемому значению в БД, аннотируется как `@GeneratedValue(strategy = GenerationType.IDENTITY)`

* Колонка, соответствующая `PRIMARY KEY` аннотируется `@Id`

```java
@Id 
@GeneratedValue(strategy = GenerationType.IDENTITY) 
@Column(name = "ID", nullable = false, unique = true) 
public long getId() { return id; }

public void setId(long id) {
    this.id = id;
}

@Column(name = "FIRST_NAME", nullable = false, unique = false)
public String getFirstName() {
    return firstName;
}

public void setFirstName(String first_name) {
    this.firstName = first_name;
}

@Column(name = "LAST_NAME", nullable = false, unique = false)
public String getLastName() {
    return lastName;
}

public void setLastName(String last_name) {
    this.lastName = last_name;
}
```
Связь между таблицами `User` и `Post` указывается через аннотацию `@OneToMany` для которой указывается режим связывания `fetch = FetchType.EAGER` и имя поля в таблице `Post` с которым идет связка `mappedBy = "author"`.
```java
@OneToMany(fetch = FetchType.EAGER, mappedBy = "author")
 public Set getBooks() { return books; }

public void setBooks(Set<Book>books) {
    this.books = books;
}
```
### Делаем тоже самое для таблицы `book`
```java
@Entity 
@Table(name = "BOOK", schema = "java_books") 
public class Book {
 private Long authorId;
 private long id;
 private String name;
 private int price;
 private String reviews; private int rating; private Author author = null; private String genre;

public Book(){

}

public Book(long id, String name, int price,  String reviews, int rating, Author author, long authorId, String genre) {
    this.id = id;
    this.name = name;
    this.price = price;
    this.reviews = reviews;
    this.rating = rating;
    this.author = author;
    this.authorId = authorId;
    this.genre = genre;
}

@Id
@GeneratedValue(strategy = GenerationType.IDENTITY)
@Column(name = "ID", nullable = false, unique = true)
public long getId() {
    return id;
}

public void setId(long id) {
    this.id = id;
}

@Column(name = "NAME", nullable = false, unique = false)
public String getName() {
    return name;
}

public void setName(String name) {
    this.name = name;
}

@Column(name = "PRICE", nullable = false, unique = false)
public int getPrice() {
    return price;
}

public void setPrice(int price) {
    this.price = price;
}

@Column(name = "GENRE", nullable = false, unique = false)
public String getGenre() {
    return genre;
}

public void setGenre(String genre) {
    this.genre = genre;
}

@Column(name = "REVIEWS", nullable = false, unique = false)
public String getReviews() {
    return reviews;
}

public void setReviews(String reviews) {
    this.reviews = reviews;
}

@Column(name = "RATING", nullable = false, unique = false)
public int getRating() {
    return rating;
}

public void setRating(int rating) {
    this.rating = rating;
}

@ManyToOne(fetch = FetchType.EAGER)
@JoinColumn(name = "AUTHOR_ID", nullable = false)
public Author getAuthor() {
    return author;
}

public void setAuthor(Author author) {
    this.author = author;
}

@Transient
public Long getAuthorId() {
    return authorId;
}

public void setAuthorId(Long authorId) {
    this.authorId = authorId;
}
```