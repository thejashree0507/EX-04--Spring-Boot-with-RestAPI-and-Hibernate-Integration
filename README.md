# Exp-04-Spring-Boot-with-REST-API-and-Hibernate-Integration

## AIM:
To develop a Spring Boot application to store and retrieve data from a Movies database using Object Relational Mapping (ORM) with Hibernate and expose it via REST APIs.

## ALGORITHM

1. Create a Spring Boot project using Maven.
2. Add the required dependencies:

   * Spring Web
   * Spring Data JPA
   * H2 Database (or MySQL)
3. Configure `application.properties` with database connection and JPA settings.
4. Create a `Movie` entity with fields such as `id`, `title`, `genre`, `releaseYear`, and `rating`.
5. Create a `MovieRepository` interface by extending `JpaRepository`.
6. Create a `MovieController` class to define REST API endpoints.
7. Implement CRUD operations:

   * GET `/movies`
   * GET `/movies/{id}`
   * POST `/movies`
   * PUT `/movies/{id}`
   * DELETE `/movies/{id}`
8. Run the Spring Boot application.
9. Test the APIs using Postman or a web browser.
10. Verify the results.

---

## PROGRAM CODE (Main Files):
## PROJECT STRUCTURE

```text
movie/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/example/movies/
│   │   │       ├── config/
│   │   │       │   └── DataInitializer.java
│   │   │       ├── controller/
│   │   │       │   └── MovieController.java
│   │   │       ├── model/
│   │   │       │   └── Movie.java
│   │   │       ├── repository/
│   │   │       │   └── MovieRepository.java
│   │   │       └── MovieApplication.java
│   │   └── resources/
│   │       └── application.properties
├── pom.xml
```

---

### pom.xml

```xml
<dependencies>

    <!-- Spring Data JPA -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-data-jpa</artifactId>
    </dependency>

    <!-- Spring Web -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-webmvc</artifactId>
    </dependency>

    <!-- H2 Database -->
    <dependency>
        <groupId>com.h2database</groupId>
        <artifactId>h2</artifactId>
        <scope>runtime</scope>
    </dependency>

</dependencies>
```
### application.properties
```
spring.application.name=Movies

spring.datasource.url=jdbc:h2:mem:testdb
spring.datasource.driverClassName=org.h2.Driver
spring.datasource.username=sa
spring.datasource.password=

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true

spring.h2.console.enabled=true
spring.h2.console.path=/h2-console

server.port=8081

```
### Movie.java
```java

package com.example.movies.entity;

import jakarta.persistence.*;

@Entity
@Table(name = "movie_details")
public class Movie {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String title;
    private String genre;

    @Column(name = "release_year")
    private int year;

    private double rating;
    private String director;

    public Movie() {
    }

    public Movie(String title, String genre, int year,
                 double rating, String director) {
        this.title = title;
        this.genre = genre;
        this.year = year;
        this.rating = rating;
        this.director = director;
    }

    public Long getId() {
        return id;
    }

    public void setId(Long id) {
        this.id = id;
    }

    public String getTitle() {
        return title;
    }

    public void setTitle(String title) {
        this.title = title;
    }

    public String getGenre() {
        return genre;
    }

    public void setGenre(String genre) {
        this.genre = genre;
    }

    public int getYear() {
        return year;
    }

    public void setYear(int year) {
        this.year = year;
    }

    public double getRating() {
        return rating;
    }

    public void setRating(double rating) {
        this.rating = rating;
    }

    public String getDirector() {
        return director;
    }

    public void setDirector(String director) {
        this.director = director;
    }
}

```
### MovieRepository.java
```java

package com.example.movies.repository;

import com.example.movies.entity.Movie;
import org.springframework.data.jpa.repository.JpaRepository;

public interface MovieRepository extends JpaRepository<Movie, Long> {

}
```

### MovieController.java
```java

package com.example.movies.controller;

import com.example.movies.entity.Movie;
import com.example.movies.repository.MovieRepository;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

import java.util.List;

@RestController
@RequestMapping("/movies")
public class MovieController {

    @Autowired
    private MovieRepository repo;

    // GET: Retrieve all movies
    @GetMapping
    public List<Movie> getAllMovies() {
        return repo.findAll();
    }

    // GET: Retrieve movie by ID
    @GetMapping("/{id}")
    public ResponseEntity<Movie> getMovieById(
            @PathVariable Long id) {

        return repo.findById(id)
                .map(ResponseEntity::ok)
                .orElse(ResponseEntity.notFound().build());
    }

    // POST: Add a new movie
    @PostMapping
    public Movie addMovie(@RequestBody Movie movie) {
        movie.setId(null);
        return repo.save(movie);
    }

    // PUT: Update an existing movie
    @PutMapping("/{id}")
    public ResponseEntity<Movie> updateMovie(
            @PathVariable Long id,
            @RequestBody Movie movieDetails) {

        return repo.findById(id).map(movie -> {

            movie.setTitle(movieDetails.getTitle());
            movie.setGenre(movieDetails.getGenre());
            movie.setYear(movieDetails.getYear());
            movie.setRating(movieDetails.getRating());
            movie.setDirector(movieDetails.getDirector());

            return ResponseEntity.ok(repo.save(movie));

        }).orElse(ResponseEntity.notFound().build());
    }

    // DELETE: Delete a movie
    @DeleteMapping("/{id}")
    public ResponseEntity<Void> deleteMovie(
            @PathVariable Long id) {

        return repo.findById(id).map(movie -> {

            repo.delete(movie);
            return ResponseEntity.noContent().<Void>build();

        }).orElse(ResponseEntity.notFound().build());
    }
}
```
### DataInitializer
```java

package com.example.movies.config;

import com.example.movies.entity.Movie;
import com.example.movies.repository.MovieRepository;

import org.springframework.boot.CommandLineRunner;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class DataInitializer {

    @Bean
    CommandLineRunner loadData(MovieRepository repository) {

        return args -> {

            if (repository.count() == 0) {

                repository.save(new Movie(
                        "Leo", "Action", 2023, 7.2, "Lokesh Kanagaraj"));

                repository.save(new Movie(
                        "Vikram", "Action", 2022, 8.3, "Lokesh Kanagaraj"));

                repository.save(new Movie(
                        "Jailer", "Action", 2023, 7.1, "Nelson"));

                repository.save(new Movie(
                        "Master", "Action", 2021, 7.3, "Lokesh Kanagaraj"));

                repository.save(new Movie(
                        "96", "Romance", 2018, 8.5, "C. Prem Kumar"));

                repository.save(new Movie(
                        "Soorarai Pottru", "Drama", 2020, 8.7, "Sudha Kongara"));

                repository.save(new Movie(
                        "Kaithi", "Thriller", 2019, 8.5, "Lokesh Kanagaraj"));

                repository.save(new Movie(
                        "Mersal", "Action", 2017, 7.5, "Atlee"));

                repository.save(new Movie(
                        "Thuppakki", "Action", 2012, 8.1, "A. R. Murugadoss"));

                repository.save(new Movie(
                        "Ratsasan", "Thriller", 2018, 8.3, "Ram Kumar"));

                System.out.println("10 Movie Records Inserted Successfully!");
            }
        };
    }
}
```
### Movie Application
```java

package com.example.movies;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class MoviesApplication {

    public static void main(String[] args) {
        SpringApplication.run(MoviesApplication.class, args);
    }
}
```




## output:
<img width="1920" height="1200" alt="Screenshot (201)" src="https://github.com/user-attachments/assets/7107ea6c-7d29-4a52-acc6-cc056a6eabf4" />

<img width="1920" height="1200" alt="Screenshot (197)" src="https://github.com/user-attachments/assets/2c277a6c-484e-44eb-9244-605ef25937c9" />

<img width="1920" height="1200" alt="Screenshot (198)" src="https://github.com/user-attachments/assets/27be18d7-27fc-4070-acb8-f8ed6d212753" />

<img width="1920" height="1200" alt="Screenshot (199)" src="https://github.com/user-attachments/assets/45688a87-b08d-49d4-aa77-3c1fbc5cf9fd" />

<img width="1920" height="1200" alt="Screenshot (200)" src="https://github.com/user-attachments/assets/88d8edeb-a936-40f7-ae30-92f13801861f" />


## Result:

Thus, the Movies CRUD application was created using Spring Boot and H2 Database. All CRUD operations (GET, POST, PUT, DELETE) were tested successfully using Postman.
