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
```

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
package com.example.movies.controller;
import com.example.movies.entity.Movies;
import com.example.movies.repository.MovieRepository;
import org.springframework.web.bind.annotation.*;

import java.util.List;

@RestController
@RequestMapping("/movies")
public class MovieController {

    private final MovieRepository movieRepository;

    public MovieController(MovieRepository movieRepository) {
        this.movieRepository = movieRepository;
    }

    @GetMapping
    public List<Movies> getAllMovies() {
        return movieRepository.findAll();
    }

    @GetMapping("/{id}")
    public Movies getMovieById(@PathVariable Long id) {
        return movieRepository.findById(id).orElse(null);
    }

    @PostMapping
    public Movies addMovie(@RequestBody Movies movie) {
        return movieRepository.save(movie);
    }

    @PutMapping("/{id}")
    public Movies updateMovie(@PathVariable Long id, @RequestBody Movies movie) {

        Movies existingMovie = movieRepository.findById(id).orElse(null);

        if (existingMovie != null) {
            existingMovie.setTitle(movie.getTitle());
            existingMovie.setGenre(movie.getGenre());
            existingMovie.setYear(movie.getYear());
            existingMovie.setRating(movie.getRating());

            return movieRepository.save(existingMovie);
        }

        return null;
    }

    @DeleteMapping("/{id}")
    public String deleteMovie(@PathVariable Long id) {

        movieRepository.deleteById(id);

        return "Movie deleted successfully";
    }
}

```

### OUTPUT:
# POST:
<img width="1440" height="900" alt="ex04post" src="https://github.com/user-attachments/assets/2eb01562-a74e-4151-8d64-22c811540385" />

# GET:
<img width="1440" height="900" alt="ex04get" src="https://github.com/user-attachments/assets/1828d55c-6939-43ac-8d69-875e2b882dd7" />

# PUT:
<img width="1440" height="900" alt="ex04put" src="https://github.com/user-attachments/assets/136863ea-59df-41a9-aa6c-388e10ca543f" />

# DELETE:
<img width="1440" height="900" alt="ex04delete" src="https://github.com/user-attachments/assets/1a0e624a-1e1d-46af-9fcb-ed82a86e31ca" />


## Result:

Thus, the Movies CRUD application was created using Spring Boot and H2 Database. All CRUD operations (GET, POST, PUT, DELETE) were tested successfully using Postman.
