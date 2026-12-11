# Exp-04 - Spring Boot with REST API and Hibernate Integration

## AIM:
To develop a Spring Boot application to store and retrieve data from a Movies database using Object Relational Mapping (ORM) with Hibernate and expose it via REST APIs.

## ALGORITHM:
1. Create a Spring Boot project using Maven.
2. Add the required dependencies:
   - Spring Web (`spring-boot-starter-webmvc`)
   - Spring Data JPA (`spring-boot-starter-data-jpa`)
   - H2 Database (`h2`)
3. Configure `application.properties` with H2 database connection, JPA settings, and `server.port=8081`.
4. Create a `Movie` entity in `com.example.demo.model` with fields `id`, `title`, `genre`, `year` (mapped to `release_year`), and `rating`.
5. Create a `MovieRepository` interface in `com.example.demo.repository` extending `JpaRepository<Movie, Long>`.
6. Create a `MovieController` class in `com.example.demo.controller` to define REST API endpoints under `/movies`.
7. Implement CRUD operations:
   - `GET /movies`
   - `GET /movies/{id}`
   - `POST /movies`
   - `PUT /movies/{id}`
   - `DELETE /movies/{id}`
8. Run the Spring Boot application (`.\mvnw.cmd spring-boot:run`).
9. Test all CRUD APIs using Postman on `http://localhost:8081/movies`.
10. Verify the results.

---

## PROJECT STRUCTURE

```text
demo/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/example/demo/
│   │   │       ├── controller/
│   │   │       │   └── MovieController.java
│   │   │       ├── model/
│   │   │       │   └── Movie.java
│   │   │       ├── repository/
│   │   │       │   └── MovieRepository.java
│   │   │       └── DemoApplication.java
│   │   └── resources/
│   │       └── application.properties
└── pom.xml
```

---

### pom.xml
```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
	<modelVersion>4.0.0</modelVersion>
	<parent>
		<groupId>org.springframework.boot</groupId>
		<artifactId>spring-boot-starter-parent</artifactId>
		<version>4.2.0</version>
		<relativePath/>
	</parent>
	<groupId>com.example</groupId>
	<artifactId>demo</artifactId>
	<version>0.0.1-SNAPSHOT</version>
	<name>demo</name>
	<properties>
		<java.version>25</java.version>
	</properties>
	<dependencies>
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-data-jpa</artifactId>
		</dependency>
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-webmvc</artifactId>
		</dependency>
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-devtools</artifactId>
			<scope>runtime</scope>
			<optional>true</optional>
		</dependency>
		<dependency>
			<groupId>com.h2database</groupId>
			<artifactId>h2</artifactId>
			<scope>runtime</scope>
		</dependency>
		<dependency>
			<groupId>org.projectlombok</groupId>
			<artifactId>lombok</artifactId>
			<optional>true</optional>
		</dependency>
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-data-jpa-test</artifactId>
			<scope>test</scope>
		</dependency>
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-webmvc-test</artifactId>
			<scope>test</scope>
		</dependency>
	</dependencies>
	<build>
		<plugins>
			<plugin>
				<groupId>org.springframework.boot</groupId>
				<artifactId>spring-boot-maven-plugin</artifactId>
			</plugin>
		</plugins>
	</build>
</project>
```

### application.properties
```properties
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

### DemoApplication.java
```java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class DemoApplication {

	public static void main(String[] args) {
		SpringApplication.run(DemoApplication.class, args);
	}

}
```

### Movie.java
```java
package com.example.demo.model;

import jakarta.persistence.Column;
import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;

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
```

### MovieRepository.java
```java
package com.example.demo.repository;

import com.example.demo.model.Movie;
import org.springframework.data.jpa.repository.JpaRepository;

public interface MovieRepository extends JpaRepository<Movie, Long> {
}
```

### MovieController.java
```java
package com.example.demo.controller;

import com.example.demo.model.Movie;
import com.example.demo.repository.MovieRepository;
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
    public List<Movie> getAllMovies() {
        return movieRepository.findAll();
    }

    @GetMapping("/{id}")
    public Movie getMovieById(@PathVariable Long id) {
        return movieRepository.findById(id).orElse(null);
    }

    @PostMapping
    public Movie addMovie(@RequestBody Movie movie) {
        return movieRepository.save(movie);
    }

    @PutMapping("/{id}")
    public Movie updateMovie(@PathVariable Long id, @RequestBody Movie movie) {
        Movie existingMovie = movieRepository.findById(id).orElse(null);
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

---

## OUTPUT:
### POST:
<img width="1917" height="1140" alt="post" src="https://github.com/user-attachments/assets/10847bc8-f616-48c3-9db0-1542a3ac51d9" />


### GET:
<img width="1917" height="1142" alt="get" src="https://github.com/user-attachments/assets/b590bb75-cfb9-43d4-9f20-2023f0348f50" />

### PUT:
<img width="1917" height="1145" alt="put" src="https://github.com/user-attachments/assets/2b544ed4-142e-4d3f-a8d4-29fd1cd0686d" />

### DELETE:
<img width="1917" height="1142" alt="delete" src="https://github.com/user-attachments/assets/d7b9aeed-37eb-4864-a360-526daa597318" />

## Result:
Thus, the Movies CRUD application was created using Spring Boot, Hibernate, Spring Data JPA, and H2 Database in VS Code. All CRUD operations (`GET`, `POST`, `PUT`, `DELETE`) were tested successfully using Postman on `http://localhost:8081/movies`.
