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
package com.example.movies;

import jakarta.persistence.Entity;
import jakarta.persistence.Id;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Column;

@Entity
public class Movie {

        @Id
        @GeneratedValue(strategy = GenerationType.IDENTITY)
        private Long id;

        private String title;
        private String genre;

        @Column(name = "release_year")
        private int year;

        private double rating;

        public Movie() {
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

}

}
```
### MovieRepository.java
```java

package com.example.movies;

import org.springframework.data.jpa.repository.JpaRepository;

public interface MovieRepository
        extends JpaRepository<Movie, Long> {
}
```
### MovieController.java
```java
package com.example.movies;

import java.util.List;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;
@RestController
@RequestMapping("/movies")
public class MovieController {

    @Autowired
    private MovieRepository repo;

    // Get all movies
    @GetMapping
    public List<Movie> getAllMovies() {
        return repo.findAll();
    }

    // Get movie by ID
    @GetMapping("/{id}")
    public ResponseEntity<Movie> getMovieById(
            @PathVariable Long id) {

        return repo.findById(id)
                .map(ResponseEntity::ok)
                .orElse(ResponseEntity.notFound().build());
    }

    // Add a new movie
    @PostMapping
    public Movie addMovie(@RequestBody Movie movie) {
        return repo.save(movie);
    }

    // Update an existing movie
    @PutMapping("/{id}")
    public ResponseEntity<Movie> updateMovie(
            @PathVariable Long id,
            @RequestBody Movie movieDetails) {

        return repo.findById(id).map(movie -> {

            movie.setTitle(movieDetails.getTitle());
            movie.setGenre(movieDetails.getGenre());
            movie.setYear(movieDetails.getYear());
            movie.setRating(movieDetails.getRating());

            return ResponseEntity.ok(repo.save(movie));

        }).orElse(ResponseEntity.notFound().build());
    }

    // Delete a movie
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
## output:

<img width="1920" height="1200" alt="Screenshot (174)" src="https://github.com/user-attachments/assets/039dd623-3bc9-4b2a-8e44-eef6d2fb6be1" />

<img width="1920" height="1200" alt="Screenshot (173)" src="https://github.com/user-attachments/assets/e7e241b8-ed9c-4794-9983-dd85abf2aeb7" />

<img width="1920" height="1200" alt="Screenshot (172)" src="https://github.com/user-attachments/assets/a0c24e13-05b7-4fc0-8bd6-cc67b2a02877" />

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/0af9f376-328f-4819-8ab3-335e29ff08f0" />

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/a48dab9a-91bb-41a2-ae16-dc6b7439e013" />

## Result:

Thus, the Movies CRUD application was created using Spring Boot and H2 Database. All CRUD operations (GET, POST, PUT, DELETE) were tested successfully using Postman.
