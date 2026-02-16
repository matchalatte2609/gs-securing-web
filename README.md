# Stony Brook University - Department of Biology Web Portal

A full-stack web application built with **Java**, **Spring Boot 4.0**, **Spring Security**, and **Thymeleaf** — simulating a university department website with a public-facing site and a secured staff dashboard.

## Features

### Public Pages
- **Home** — Department landing page with hero section, statistics, feature cards, and news feed
- **Course Catalog** — Browse undergraduate Biology courses with search/filter UI, credit info, and semester availability
- **Research Programs** — Explore 6 research areas (Molecular Biology, Ecology, Genetics, Neuroscience, Marine Biology, etc.) with faculty and lab details

### Secured Staff Portal
- **Login** — Custom form-based authentication with error/logout handling
- **Staff Dashboard** — Protected admin panel with statistics cards, recent announcements, and quick action buttons
- **Session Management** — Login/logout flow with CSRF protection

### Security
- Spring Security `SecurityFilterChain` with URL-based authorization
- BCrypt password encoding
- Role-based access control (`ROLE_USER`)
- CSRF protection enabled by default

### Frontend
- Responsive design with CSS Grid and Flexbox (mobile hamburger menu, breakpoints at 992px, 768px, 480px)
- Stony Brook University branding (`#990000` red, dark grey, light grey palette)
- Pure HTML/CSS — no external frameworks or libraries
- Hover transitions, shadows, gradient backgrounds, and card-based layouts

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Backend | Java 17+, Spring Boot 4.0.0 |
| Security | Spring Security 6, BCrypt |
| View Engine | Thymeleaf + Thymeleaf Extras Spring Security 6 |
| Build | Maven (with wrapper) |
| Testing | JUnit 5, MockMvc, Spring Security Test |

## Project Structure

```
src/
├── main/
│   ├── java/com/example/securingweb/
│   │   ├── SecuringWebApplication.java    # Application entry point
│   │   ├── MvcConfig.java                 # View controller route mappings
│   │   └── WebSecurityConfig.java         # Security filter chain & user store
│   └── resources/templates/
│       ├── home.html                      # Public landing page
│       ├── courses.html                   # Public course catalog
│       ├── research.html                  # Public research programs
│       ├── login.html                     # Custom login form
│       └── hello.html                     # Protected staff dashboard
└── test/
    └── java/com/example/securingweb/
        └── SecuringWebApplicationTests.java   # 5 integration tests
```

## Getting Started

### Prerequisites
- Java 17 or higher

### Build & Run

```bash
./mvnw clean package
./mvnw spring-boot:run
```

The application starts at **http://localhost:8080**.

### Default Credentials

| Username | Password | Role |
|----------|----------|------|
| `user` | `password` | `USER` |

### Routes

| Route | Access | Description |
|-------|--------|-------------|
| `/` | Public | Home page |
| `/courses` | Public | Course catalog |
| `/research` | Public | Research programs |
| `/login` | Public | Login form |
| `/hello` | Authenticated | Staff dashboard |

## Tests

```bash
./mvnw test
```

Runs 5 integration tests covering:
- Valid login authentication
- Invalid login rejection
- Public endpoint access (200 OK)
- Protected endpoint redirect to login (302)
- Authenticated access to dashboard

## Screenshots

### Home Page
The landing page features a hero section, department statistics, feature cards, and a news feed — all styled with Stony Brook University branding.

![Home - Hero](screenshots/home-hero.png)

![Home - Feature Cards](screenshots/home-cards.png)

![Home - News & Events](screenshots/home-news.png)

### Course Catalog
Browse undergraduate Biology courses with search/filter bar, credit info, tags, and semester availability.

![Course Catalog](screenshots/courses.png)

### Research Programs
Explore six research areas with gradient-colored cards, lab counts, and faculty details.

![Research Programs](screenshots/research.png)

### Staff Login
Custom form-based login page with Stony Brook branding and error/success alerts.

![Staff Login](screenshots/login.png)

### Staff Dashboard (Protected)
After logging in, staff members see a personalized dashboard with quick stats, recent announcements, and action buttons for content management.

![Staff Dashboard](screenshots/dashboard.png)

## License

This project is based on the [Spring Getting Started Guide: Securing a Web Application](https://spring.io/guides/gs/securing-web/) and extended with a custom frontend and additional pages.
